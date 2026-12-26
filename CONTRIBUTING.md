# Contribute to Tailscale OHOS core

Start with the [English overview](README.md) or [中文说明](README.zh-CN.md). Keep changes focused on this library, its patches, build scripts and examples.

## Where to report a problem

| Symptom | Project |
| --- | --- |
| Reproducible bridge, C API, loader example or pinned patch failure | [Core issue form](https://github.com/flypigJ/tailscale-ohos-core/issues/new/choose) |
| MeshArc screens, app installation, system VPN lifecycle or its application-specific exports | [MeshArc issues](https://github.com/flypigJ/MeshArc/issues) |
| Compiler bootstrap or runtime problem reproducible with the toolchain example alone | [Go port issues](https://github.com/flypigJ/go-ohos/issues) |
| A sensitive defect or disclosure | [Private reporting guidance](SECURITY.md) |

Include the Git commit, host OS and architecture, Go identity, target SDK/API and the first failing step. Provide a short reproduction and a redacted error. Never attach login URLs, keys, private node state, provisioning files or identifying device logs.

## Before a pull request

1. Explain the use case or failure. Preserve copyright headers and identify adapted code.
2. Add a regression test for behavior changes. Explain any effects on the [C contract](docs/api.md), file formats or persisted state.
3. From the core root, run the applicable checks below. Report what passed, failed or could not run.
4. Update both overviews and the affected instructions if scope or compatibility changed. Use the [maintenance guide](docs/maintenance.md) when updating a dependency or patch.

| Change | Checks to report |
| --- | --- |
| Documentation or API inventory | `python scripts/check_docs.py` and `python scripts/check_api.py` |
| Python tooling | `python -m unittest discover -s tests -v` |
| Go bridge or patches | [Prepare the dependency and run Linux tests](docs/build.md#prepare-tailscale) |
| Native ABI, TUN, runtime or state handling | [Native build](docs/build.md#windows-native-build), [device probe](examples/hap-probe/README.md) and the applicable signed-app behavior |

API 26 / arm64 is the documented target. Additional targets need their own evidence. Keep large binaries in controlled build artifacts. Do not change a source lock solely to bypass failed verification.
