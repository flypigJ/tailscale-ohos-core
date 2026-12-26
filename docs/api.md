# C interface reference

[Integration](integration.md) · [中文接入指南](quickstart.zh-CN.md) · [Public header](../include/tailscale_ohos.h) · [Go entry points](../main.go)

This reference covers the standalone bridge's 41 exports. Check [MeshArc compatibility](integration.md#mesharc-compatibility) before reusing an application binding. To compare names in this table, the public header and Go exports, run `python scripts/check_api.py` from the core root. The native build also checks generated signatures and ELF exports.

## Common rules

- Pass string arguments as NUL-terminated UTF-8 and keep them valid until the synchronous call returns. Supply integers where the header requires `int`. Preserve Go `int64` identifiers and byte counts without rounding them through a JavaScript number.
- Check for null before reading a returned `char *`. Copy every non-null result and release it once with `TSFreeString`, even if it contains an error or the empty string. Input strings remain yours.
- Calls can block on locks, I/O or network requests. Run them off the UI thread. A successful start response means startup was requested. Poll state and verify real traffic separately.
- Text status generally begins with `OK`, `FAILED`, `PENDING` or `STOPPED`, with `|` separators. An `OK` prefix alone is not evidence of authentication or traffic readiness. JSON operations use their own `state`/`reason` fields. Do not apply one parser to every export.
- Account, peer, file and authentication results can contain private information. Do not log whole responses or attach them unredacted to issues. Treat unknown JSON fields as additive and unknown states as unsupported, not successful.

## Identity, lifecycle and authentication

| Export | Inputs and result |
| --- | --- |
| `TSHello` | No arguments. Human-readable downstream Go identity and platform. No network check |
| `TSTailscaleVersion` | No arguments. Tailscale version string |
| `TSBackendStart` | Absolute private `stateDir`, `deviceModel`, `osVersion`, `controlURL`. Returns text startup status. Creates/opens persisted state |
| `TSBackendRestartWithTun` | Same four strings plus valid platform `fd`. Duplicates the descriptor and restarts with external TUN. Returns text status |
| `TSBackendStop` | No arguments. Stops the backend and returns text status. Not account logout |
| `TSBackendLogout` | No arguments. Requests logout and local preference cleanup. Returns text status |
| `TSBackendStatus` | No arguments. Text state and diagnostics, including `state=`, `tun=`, traffic counters and startup phase when available |
| `TSBackendSnapshot` | No arguments. JSON containing `status`, `exitNodes`, `peers`, `networkSettings`, `account`, `taildrop`, `taildrive`, `meshArcReceiver` |
| `TSBackendAuthURL` | No arguments. Returns an HTTP(S) login URL, `PENDING` text or `FAILED` text. Polling can start interactive login once per backend generation |
| `TSBackendLoginWithAuthKey` | `authKey`: a device authentication key. Management/API and OAuth client keys are rejected. If the text includes `needs_approval`, wait for approval before progressing |
| `TSBackendAccount` | No arguments. Account JSON: display/login names, profile picture URL, Tailnet/device names, addresses, approval and expiry state |
| `TSFreeString` | One library-returned pointer. Returns `void`. NULL is accepted by the underlying C allocator |

Select the control server explicitly. [The bridge](../backend.go) trims whitespace and trailing path slashes, accepts an HTTP(S) URL with a host and rejects embedded credentials, query strings and fragments. Prefer HTTPS. Request an auth URL only for an intentional browser login. Reuse the same absolute private directory and control URL for a persisted identity. Do not run two processes against that identity. Do not store an authentication key in a sample project or public build configuration.

## VPN, preferences and peers

| Export | Inputs and result |
| --- | --- |
| `TSBackendVPNConfig` | No arguments. On success, `IPv4\|IPv6\|comma-separated-CIDR-routes`. IPv6 may be empty. On failure, `FAILED` text. This is not JSON and does not configure platform DNS |
| `TSBackendNetworkSettings` | No arguments. JSON booleans `routeAll` and `exitNodeAllowLANAccess` |
| `TSBackendSetNetworkSetting` | Pass `routeAll` or `exitNodeAllowLANAccess` as `key` and zero or one as `enabled`. Returns text status and persists the preference |
| `TSBackendExitNodes` | No arguments. JSON array of `{id,name,online,selected}`. Unavailable state can produce an empty array |
| `TSBackendSetExitNode` | `id` from the exit-node list. An empty string disables selection. Returns text status. Update app routes separately |
| `TSBackendPeers` | No arguments. JSON array with stable `key`, display metadata, addresses, online/exit/expiry state and LocalSend status |
| `TSBackendNetworkChanged` | `interfaceName`: the host-selected interface. Returns text refresh status. Does not change the system's default network |
| `TSBackendPeerProbe` | No arguments. TSMP diagnostic against an eligible peer. Text status, not application-protocol reachability |
| `TSBackendPeerConnectivity` | `peerKey` from the peer list. JSON with state/reason, sent/received/loss counts, latency metrics, path type and relay region |
| `TSBackendLocalSendRefresh` | No arguments. Refreshes peer service information. Text status. Performs network work |
| `TSBackendSunshineProbe` | `peerKey`. JSON with state, check time, latency and optional server metadata/error category |
| `TSBackendMediaServiceProbe` | `peerKey`. JSON with state, check time and discovered media services (`type`, `name`, `url`, optional version/latency) |

### Parse the VPN configuration

Check for a `FAILED` response first. For success, split the string into exactly three fields at `|` and retain an empty second field. A value shaped like `<IPv4>||<CIDR>,<CIDR>` has no assigned IPv6 address. Parse the route list separately. If the selected exit route is missing, the bridge can return `FAILED | VPN config | exit route unavailable`. Do not treat those words as addresses.

### Identify the destination

Use opaque peer keys returned by this bridge for the selected account. Use the exit-node list's `id` for exit selection and the file target's `key` for sending. Keep these values separate from device authentication keys. Byte counters are bytes, latency fields ending in `Ms` are milliseconds, and timestamps ending in `Ms` are Unix milliseconds. Neither a diagnostic response nor a selected exit-node preference proves platform routing works.

## File operations

These operations can transfer or delete files. The application must obtain the user's intent, constrain local paths to its private storage and handle cancellations from another worker. Send/download/upload calls perform the transfer synchronously. Poll snapshots independently if progress is needed.

| Export | Input and result |
| --- | --- |
| `TSBackendTaildropSend` | JSON `taildropSendRequest`. Returns transfer JSON |
| `TSBackendTaildropCancel` | No arguments. Cancels the tracked send and returns its transfer snapshot |
| `TSBackendTaildropIncomingSnapshot` | No arguments. JSON array of incoming file name, declared size, received bytes and start time |
| `TSBackendTaildropReceive` | JSON `taildropReceiveRequest`. Returns action result with request ID, state/reason, name, size and local path |
| `TSBackendTaildriveList` | JSON `{"path":"/"}` or a valid remote path. Returns state, normalized path, entries and optional reason |
| `TSBackendTaildriveStat` | JSON with `path`. Returns state, entry metadata and optional reason |
| `TSBackendTaildriveMutate` | JSON with `operation`, `path`, optional `newPath`/`overwrite`. Operations are `mkdir`, `delete`, `rename`, `move` |
| `TSBackendTaildriveDownload` | JSON `taildriveTransferRequest`. Tracked download, returns transfer JSON |
| `TSBackendTaildriveManualDownload` | Same request. An independent manual download outside the single tracked preview slot. Its progress is not represented by that slot |
| `TSBackendTaildriveUpload` | JSON `taildriveTransferRequest`. Tracked upload, returns transfer JSON |
| `TSBackendTaildriveTransferSnapshot` | No arguments. Current tracked transfer JSON. Idle when no transfer has started |
| `TSBackendTaildriveCancel` | No arguments. Cancels the tracked transfer and returns its snapshot. Does not promise cancellation of an independent manual download |

[backend.go](../backend.go) and [taildrive.go](../taildrive.go) define the request fields.

| Request | Fields |
| --- | --- |
| `taildropSendRequest` | Integer `requestId`, opaque `targetKey`, absolute `outboxRoot`, `files` array of `{path,name,size}`. Sizes are bytes |
| `taildropReceiveRequest` | Integer `requestId`, `action` (`stage`, `delete`, `clear`), `name`, `inboxRoot`, `path`. Required fields depend on the action |
| `taildriveTransferRequest` | Integer `requestId`, `remotePath`, absolute `localRoot`, `localPath`. Optional `sourceModifiedAtMs` and `overwrite` |

### Taildrop staging and deletion

Use a positive `requestId`. A send batch contains 1–100 regular files. Each resolved source must be under the outbox root and its byte size must match `size`. Report success only when the send reaches `completed`.

| Receive action | Required fields in addition to `requestId` and `action` | Result |
| --- | --- | --- |
| `stage` | Waiting file `name`, absolute `inboxRoot`, `path` equal to `<inboxRoot>/<requestId>.taildrop` | `staged` means the private copy is ready for the app to export. The waiting file remains |
| `delete` | Waiting file `name` with empty `inboxRoot` and `path` | `completed` means that waiting file was deleted |
| `clear` | Empty `name`, `inboxRoot` and `path` | On `completed`, `size` is the number of waiting files removed |

Confirm the export destination and finish the external copy before requesting deletion. A clear operation deletes files individually. On failure, refresh the waiting list before offering another attempt.

### Taildrive paths and completion

Start with `{"path":"/"}` for `TSBackendTaildriveList`. Wait for `state` to be `ready`, then follow the paths returned in `entries`. Pass absolute WebDAV paths without a scheme, host, query, fragment, dot segments or encoded separators. Transfer requests require a positive `requestId` and absolute `localRoot` and `localPath`, with the path inside the root.

Match progress by request ID. `queued` and `transferring` are intermediate states. A tracked transfer reports `completed` on success. Check `reason` on failure before retrying, especially for `file_exists`. Use the direct return value for an independent manual download.

## Diagnostics

| Export | Input and result |
| --- | --- |
| `TSBackendPathDiagnostic` | JSON command. Returns a schema-1 diagnostic envelope with result, build identity and trace |
| `TSControlProbe` | No arguments. Starts/polls DNS/TLS diagnostics for `controlplane.tailscale.com`. Text result. It does not test a custom control URL |
| `TSProbeEngine` | No arguments. Creates and closes a diagnostic userspace engine. Text result. It is not backend login or a connectivity test |
| `TSTunFDProbe` | Valid platform `fd`. Adapts and closes a duplicate. Text result. Caller retains original descriptor ownership |
| `TSMediaProbeSelfTest` | No arguments. Runs built-in media response classification checks and returns JSON with `state` and `cases`. No peer is contacted |

### Path diagnostics

Send commands as UTF-8 JSON up to 2,048 bytes. Parse `schema` and `result` before reading `trace`. Use [path_diagnostics.go](../path_diagnostics.go) for the complete envelope and numeric host fields.

| Action | Behavior |
| --- | --- |
| `{"action":"start","seconds":30}` | Start a consented capture. An active, ready external TUN is required. Check for `vpn_unavailable` |
| `snapshot` | Read the current trace. An active capture also asks the server for a fresh snapshot |
| `host` | Record measured interface and protection metadata while capture is active. Leave unobserved values unknown |
| `probe` | Start a bounded active probe. `probe_started` means it was scheduled. Handle `capture_disabled`, `probe_busy` and `probe_rate_limited` |
| `stop` / `clear` | Stop capture or clear the recorded data |

The probe has a 12-second context deadline and a 30-second start interval. Keep diagnostics opt-in. Review and redact any report before sharing. Use `buildSource` to match the trace to its build receipt.
