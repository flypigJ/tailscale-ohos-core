# Integrate the C ABI

[中文接入指南](quickstart.zh-CN.md) · [Build](build.md) · [API reference](api.md) · [Validation](validation.md)

Use the library and header produced together by the [native build](build.md#windows-native-build). The consuming Stage-model application supplies its abilities, VPN permissions, signing and lifecycle handling.

## MeshArc compatibility

This preview comes from a [recorded MeshArc extraction](extraction.json). Its [public header](../include/tailscale_ohos.h) declares 41 symbols. [MeshArc v2.3.0](https://github.com/flypigJ/MeshArc/blob/v2.3.0/native/go_bridge/main.go) exports 46. Both report Tailscale 1.104.5.

| Additional MeshArc symbol | Application use |
| --- | --- |
| `TSBackendTrimMemory` | Memory pressure handling |
| `TSBackendPeerSnapshot` | Targeted peer state |
| `TSBackendDNSConfig` | DNS configuration |
| `TSBackendDNSRuntime` | DNS runtime operations |
| `TSBackendPortForward` | Port forwarding |

Build MeshArc with its [own engine lock](https://github.com/flypigJ/MeshArc/blob/v2.3.0/native/engine-lock.json) and [application build steps](https://github.com/flypigJ/MeshArc/blob/main/docs/development.md). A matching filename or upstream version cannot satisfy missing symbols. For a new integration, compile against this repository's header and check every symbol you call.

## Ownership

All returned `char *` values are allocated by the Go library. Copy the value before calling `TSFreeString` exactly once. Input strings must remain valid for the duration of the synchronous C call. Never free a returned string with the host application's allocator.

The backend is a process-wide singleton. Use one VPN-owning process per node identity. Stop the old backend before transferring ownership. Do not use `dlclose` while any Go runtime, callback or worker is alive.

## Connection sequence

1. Call `TSHello` and `TSTailscaleVersion` to identify the loaded library. These are not connectivity checks.
2. Call `TSBackendStart` with an absolute app-private state directory, device description, OS version and explicitly chosen control URL.
3. Poll `TSBackendStatus`. Reuse an authenticated session. Only request `TSBackendAuthURL` after the user chooses browser sign-in, since polling it can start an interactive login. Handle `PENDING` with bounded polling. For device-key login use `TSBackendLoginWithAuthKey` instead. Keep URLs and keys out of logs.
4. Once the backend reports `Running`, read `TSBackendVPNConfig`. Handle `FAILED` before splitting the three fields. An empty IPv6 field is valid. If exit-node restoration is pending or the exit route is unavailable, report that condition and wait for a usable configuration. Do not silently drop a selected exit node.
5. In the VPN Extension, obtain user authorization and create the system VPN configuration. The application owns system addresses, routes and DNS and must prevent control/DERP traffic from looping through its own tunnel.
6. Pass the descriptor returned by the platform to `TSBackendRestartWithTun`. The bridge duplicates it. The caller retains ownership of the original descriptor. Check the returned status.
7. Validate real traffic. `Running` or a successful ping alone does not prove application traffic, DNS, exit-node or subnet behavior.
8. On disconnect, call `TSBackendStop` and tear down the platform VPN. Reserve `TSBackendLogout` for an explicit account sign-out.

Use an asynchronous N-API worker for operations that can block. A worker completing after a UI page closes must not update a stale page/session. Do not infer safe concurrency from the C interface alone.

## If a connection stalls

| Observation | Next check |
| --- | --- |
| `TSBackendAuthURL` returns `PENDING` | Check backend startup, the current login attempt and device approval. Avoid restarting the backend on every poll |
| Startup cannot acquire the state lease | Locate the other owner and stop it cleanly. Preserve the state directory |
| `TSBackendVPNConfig` returns `FAILED` | Check the reason, backend state, assigned IPv4 address and selected exit route before creating a tunnel |
| IP access works but names fail | Check the app's system DNS settings and resolver reachability separately |
| TSMP succeeds but an application fails | Test the actual service address, protocol and port, its listener and the applicable access rules |
| Network changes interrupt traffic | Re-evaluate the physical interface and route protection, send `TSBackendNetworkChanged` and verify traffic again |

## Interface groups

| Group | C exports / behavior |
| --- | --- |
| Identity and lifecycle | `TSBackendStart`, `TSBackendStop`, `TSBackendLogout`, `TSBackendRestartWithTun` |
| Authentication/status | `TSBackendAuthURL`, `TSBackendLoginWithAuthKey`, `TSBackendStatus`, `TSBackendSnapshot` |
| Routes and peers | `TSBackendVPNConfig`, `TSBackendPeers`, `TSBackendExitNodes`, settings and exit-node setters |
| File operations | `TSBackendTaildrop*`, `TSBackendTaildrive*` use per-operation JSON |
| Service and path checks | LocalSend, Sunshine, media and path diagnostics; the caller chooses targets and controls consent |
| Memory | `TSFreeString` |

The full signatures are in [the header](../include/tailscale_ohos.h). See the [C interface reference](api.md) for all 41 exports, response types and request fields. Check the corresponding Go function for exact validation rules.

## State migration and recovery

State is isolated by the control URL. First use of the upgraded engine creates a private backup and marker and holds an exclusive lease. A corrupt backup/marker stops startup. State and keys must remain inside the application sandbox.

Installing an older binary is not a state rollback. After new-engine writes, stop all processes and perform app-owned offline restoration using the validated backup procedure before an old-engine launch. The internal restoration function is tested but is not exported as a public recovery command. This preview does not ship a one-click recovery application.

## Loader results

[examples/smoke.c](../examples/smoke.c) checks library loading and string ownership without logging in or modifying account state. Compile it with the matching SDK C compiler and run only in an authorized target environment. A desktop host cannot execute an arm64 HarmonyOS library.

The smoke client takes exactly one argument, the absolute path to the target library. Its process exit codes are defined in [smoke.c](../examples/smoke.c).

| Code | Meaning |
| --- | --- |
| `0` | Both identity calls returned non-null strings. Compare the printed versions with the build receipt |
| `2` | Missing or extra command-line argument |
| `3` | `dlopen` failed. Check the path, dependencies and loader policy |
| `4` | `TSHello`, `TSTailscaleVersion` or `TSFreeString` could not be resolved |
| `5` | An identity call returned a null pointer |

A shell permission error before the program starts is a separate failure. The [recorded shell attempt](validation.md#device-boundary) stopped at exit 126. Use the [signed Debug HAP probe](../examples/hap-probe/README.md) for application-context checks. It covers the full export list.
