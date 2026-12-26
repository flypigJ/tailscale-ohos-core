# Build the native core

[中文构建与接入](quickstart.zh-CN.md) · [Integrate the library](integration.md) · [Recorded results](validation.md)

Choose the Linux path for behavioral tests or the Windows path to produce an arm64 shared library. Both start in a [core checkout](../README.md#check-the-checkout). Stop at the first failed command. The two paths use different Go installations.

## Prerequisites

- Git and Python 3.11 or newer.
- The `flypigJ/go-ohos` source commit named by `toolchain_commit` in [source.json](../source.json), bootstrapped using that repository's instructions. Its compiler identifies itself as `go1.27.3-ohos-devel`.
- Huawei's **API 26 Release native SDK**, containing `oh-uni-package.json`, `llvm/bin` and `sysroot`. SDK release type is unrelated to the app's Debug/Release signing mode.
- Network access for pinned Go modules and the initial Tailscale checkout.

Windows/amd64 is the initial native-build qualification environment. Linux is used for bridge host tests. Other host builds need their own recorded qualification. The Python scripts being portable is not proof of a successful macOS native build.

## Prepare Tailscale

From the core root, run these commands with Python 3.11+ (`python3` on Linux). The [module replacement](../go.mod) resolves `tailscale.com` to `.deps/tailscale`.

```bash
python scripts/manage.py prepare
python scripts/manage.py verify
```

On the first run, `prepare` fetches `v1.104.5`, checks its commit against [source.json](../source.json) and applies `platform.patch` followed by `cold-peer.patch`. The expected changes appear as **staged files inside the dependency checkout**. Leave them in place. On subsequent runs `prepare` verifies the existing checkout. `verify` checks the local inputs without cloning.

If verification fails, inspect `git -C .deps/tailscale status --short` and `git -C .deps/tailscale diff --stat HEAD`. Save any local edits. For an interrupted first checkout, try a separate fresh core clone. Resetting the dependency would also remove the required patches.

## Linux host tests

From the prepared core root, use official Go 1.27.3 on Linux/amd64.

```bash
go version
python3 scripts/check_docs.py
python3 scripts/check_api.py
python3 -m unittest discover -s tests -v
python3 scripts/manage.py test --go-root "$(go env GOROOT)"
```

Check `out/host-tests.json` for `status`, the package list and the counts including subtests. The script sets `CGO_ENABLED=0` and uses readonly modules. Tests cover state leases, lifecycle, routing and file services. This path excludes the platform C entry file. [Core checks](../.github/workflows/core.yml) runs the same checks in CI.

## Windows native build

From the prepared core root, use PowerShell with official Go 1.27.3 on PATH. Create a dedicated sibling checkout if `../go-ohos` does not yet exist. If you have one already, check its working tree and preserve local edits before switching commits.

```powershell
git clone https://github.com/flypigJ/go-ohos.git ../go-ohos
```

Select the toolchain commit from the core lock. Capture the **official** Go root before bootstrapping. The [pinned port guide](https://github.com/flypigJ/go-ohos/blob/9f8bcc797b210e67c32e538df4af4293cf420d0e/ohos/docs/build.md) covers compiler setup.

```powershell
go version
$bootstrap = go env GOROOT
$pin = (Get-Content source.json | ConvertFrom-Json).toolchain_commit
git -C ../go-ohos checkout --detach $pin
python ../go-ohos/ohos/scripts/manage.py verify
python ../go-ohos/ohos/scripts/manage.py bootstrap --bootstrap $bootstrap
```

You can reuse a valid bootstrap receipt for that exact checkout. Set `$nativeSdk` to your installed native SDK directory. The example uses DevEco Studio's default Windows path. The build takes the **port checkout** as `--go-root`.

```powershell
$goRoot = (Resolve-Path ../go-ohos).Path
$nativeSdk = 'C:/Program Files/Huawei/DevEco Studio/sdk/default/openharmony/native'
python scripts/manage.py build --go-root $goRoot --sdk $nativeSdk
Get-Content -Raw out/arm64-v8a/build.json
Get-FileHash -Algorithm SHA256 out/arm64-v8a/libtailscale_go.so
```

The script validates the Go source commit, runtime/compiler source manifest, compiler binary receipts, identity and SDK baseline. It builds with `GOTOOLCHAIN=local`, `GOENV=off`, `GOWORK=off`, readonly modules, `GOOS=openharmony`, `GOARCH=arm64` and CGO. It does not modify persistent Go settings or install an app.

| Output | Use |
| --- | --- |
| `out/arm64-v8a/libtailscale_go.so` | Unstripped native library. Retain for debugging |
| `out/arm64-v8a/libtailscale_go.h` | Generated C ABI. Checked against the public header |
| `out/arm64-v8a/smoke` | SDK-compiled minimal loader. Execution is a separate device step |
| `out/arm64-v8a/build.json` | Input identity, source and binary hashes, SDK and result |

Do not reuse an old `build.json` after a failed build. A failed compilation writes a failed receipt. A new binary requires new symbol/package matching and device verification in its consuming application.

Check for `status: passed`, `c_exports: 41` and a matching `library_sha256`. Both `test` and `build` accept `--module-cache` for an existing Go module download directory. Keep the header, library and receipt together. Compare the packaged library after any stripping step, then run the [HAP probe](../examples/hap-probe/README.md).

## Common failures

| Failure | Action |
| --- | --- |
| Wrong toolchain commit or identity | Check out the pinned Go commit and bootstrap it. Stock Go cannot substitute |
| Source digest or patch set differs | Inspect local changes. Do not edit the lock merely to suppress the error |
| SDK baseline rejected | Point `--sdk` at the complete API 26 native SDK, not its parent directory |
| Module download failed | Restore network access and rerun. No automatic dependency upgrade is performed |
| Build succeeds, app cannot load | Inspect native dependencies, package symbols and target loader behavior. Host checks do not establish device support |
