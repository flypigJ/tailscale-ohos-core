# Tailscale OHOS core

[简体中文](README.zh-CN.md) · [Build](docs/build.md) · [Integration](docs/integration.md) · [C API](docs/api.md) · [Validation](docs/validation.md) · [Maintenance](docs/maintenance.md)

[![Linux host checks](https://github.com/flypigJ/tailscale-ohos-core/actions/workflows/core.yml/badge.svg?branch=main)](https://github.com/flypigJ/tailscale-ohos-core/actions/workflows/core.yml)

Build a Tailscale engine for an **arm64 HarmonyOS application**. This developer preview compiles a Go bridge into `libtailscale_go.so` with [41 C exports](include/tailscale_ohos.h). Your app supplies the system VPN, routes, DNS, permissions and lifecycle.

**Looking for the app?** See [MeshArc](https://github.com/flypigJ/MeshArc) for installation and user guides. MeshArc [v2.3.0](https://github.com/flypigJ/MeshArc/tree/v2.3.0) builds its own 46-export bridge. Replacing its library with this preview leaves five symbols missing. [Compare the interfaces](docs/integration.md#mesharc-compatibility).

## Choose a starting point

| Goal | Start here | What you get |
| --- | --- | --- |
| Check this checkout | [Local checks](#check-the-checkout) | Script tests, documentation links and export inventory |
| Exercise bridge behavior | [Linux host tests](docs/build.md#linux-host-tests) | Test results with CGO disabled |
| Build the native library | [Windows build](docs/build.md#windows-native-build) | Library, generated header, smoke client and build receipt |
| Load it in a signed app | [Debug HAP probe](examples/hap-probe/README.md) | A repeatable check of the loader, callbacks and engine |
| Connect a device | [Integration sequence](docs/integration.md#connection-sequence) | Application responsibilities from sign-in through shutdown |

## Check the checkout

With Git and Python 3.11 or later, run from a parent directory in a shell where `python` invokes Python 3. Use `python3` on systems that require it.

```bash
git clone https://github.com/flypigJ/tailscale-ohos-core.git
cd tailscale-ohos-core
python scripts/check_docs.py
python scripts/check_api.py
python -m unittest discover -s tests -v
```

These checks run without the Huawei SDK. To fetch and verify Tailscale, continue with [dependency preparation](docs/build.md#prepare-tailscale) from this directory.

## What the preview includes

- [Tailscale v1.104.5](https://github.com/tailscale/tailscale/tree/73a48057aaf5f60e4f770b398e9b7af576b01dbe) plus [platform](patches/platform.patch) and [cold-peer](patches/cold-peer.patch) patches. [source.json](source.json) pins the inputs and expected file hashes.
- The [OpenHarmony Go toolchain](https://github.com/flypigJ/go-ohos/tree/9f8bcc797b210e67c32e538df4af4293cf420d0e) (`go1.27.3-ohos-devel`) builds a CGO shared library for **HarmonyOS API 26 / arm64**. The bridge is a Go `package main`. Use its C interface from native code.
- Backend startup, external TUN handoff, peer and route preferences, Taildrop, Taildrive, service probes and opt-in path diagnostics. [The API reference](docs/api.md) distinguishes text responses, JSON and caller-owned resources.

On 2026-11-05 a signed Debug HAP loaded the core in three cold processes, exercised 1,200 threaded callbacks and checked all 41 exports and engine initialization. [The recorded results](docs/validation.md) cover those specific binaries. Test VPN traffic, DNS, migration and background behavior in your own signed application.

## Maintenance and attribution

[Upstream monitoring](docs/maintenance.md) tracks stable releases and changes to `main`. Maintainers review patches and collect fresh evidence before changing pins. [Contribute](CONTRIBUTING.md) · [Report a defect](https://github.com/flypigJ/tailscale-ohos-core/issues/new/choose) · [Report a sensitive issue](SECURITY.md)

Original material solely owned by flypigJ is licensed under [MITNC-1.0](LICENSE). Other contributors’ existing [BSD-3-Clause](LICENSE-BSD-3-Clause) grants remain in effect. Dependencies retain their own licenses and [notices](NOTICE.md). This community project is independent of Tailscale and Huawei. It distributes no commercial SDK, signing credentials or provisioning profiles.
