# Maintain the port

## Update cadence and responsibility

The [scheduled workflow](../.github/workflows/upstream.yml) compares stable upstream releases and `main` with [upstream.json](../upstream.json) daily. [source.json](../source.json) pins the inputs that actually build. The monitor keeps a single tracking issue open while a newer stable version or an unreviewed mainline commit exists. It updates changed reports and closes the tracker once both conditions clear.

To inspect the same comparison without editing issues, run the following from the core root with Python 3.11+ and GitHub API access.

```bash
python scripts/upstream.py
```

Compare `qualified` with `latest` and inspect `new_release` and `mainline_changed` separately. The [monitor](../scripts/upstream.py) reserves `--issue` for the configured repository workflow.

GitHub Actions dependencies are pinned to full commit hashes. Dependabot is configured to propose grouped weekly action updates. Maintainers review release notes and passing CI before merging. Version-update execution on a fork depends on its repository settings, so a configuration file alone is not proof that Dependabot has run.

Monitoring is automatic. Integration and validation are separate work. This project does not promise an unconditional same-day release or merge untested upstream code. Security releases take priority over new features. A newly opened tracker means triage is needed, not that the new version is supported.

## Review an upstream change

1. Read the upstream release/security notes and compare changes affecting runtime, networking, state and public interfaces.
2. Create a `codex/upstream-<version>` or contributor feature branch from the current qualified revision. Keep the last qualified branch/tag available.
3. Replay platform changes on the exact upstream commit. Resolve conflicts by understanding the new implementation. Remove patches already covered upstream.
4. Update source manifests from the reviewed result. Never change hashes merely to make a failed verification green.
5. Run script tests, host behavioral tests and native SDK compilation. Record failures and skipped checks separately.
6. For runtime, C ABI, TUN, authentication or state changes, perform target-device checks. Prior-device evidence does not transfer automatically to a rebuilt binary.
7. Open a focused PR with the upstream version/commit, retained/dropped patches, compatibility impact and validation links. Merge only after review and passing required checks.
8. Update `qualified_tag` after a validated upgrade. Update `observed_mainline_commit` after explicitly reviewing that branch delta. This acknowledges triage, not a release.

## Check the interface before changing a pin

From the core root, run `python scripts/check_docs.py` and `python scripts/check_api.py`. The latter checks 41 names across [main.go](../main.go), the [C header](../include/tailscale_ohos.h) and [API reference](api.md). A changed signature also requires comparing the generated header and the packaged ELF exports. Review the [probe inventory](../examples/hap-probe/src/main/cpp/exports.inc) and [consumer compatibility table](integration.md#mesharc-compatibility) together. Never infer binary compatibility from the upstream version alone.

## Keep evidence usable

Record the actual source commit, toolchain identity, SDK/API, commands, exit codes and binary SHA-256. Keep raw credentials, node identities, login URLs, account state and signing material out of commits, issues and Actions artifacts. Target logs require deliberate redaction before publication.

CI artifacts are intermediate build outputs, not automatically supported releases. A public binary should be tied to an immutable source tag, accompanied by checksums and a compatibility matrix, and clearly identify this downstream project.

## Documentation rules

- The README answers what the project does, supported scope, prerequisites and the first runnable command.
- Build, integration, maintenance and validation guides have separate tasks. Use descriptive links and at most three heading levels.
- Every command must have a working-directory context. Explain required user-specific paths. Do not present fabricated test results or placeholder credentials as working examples.
- Distinguish host tests, cross-compilation, packaging, installation and device behavior. A skipped/unrun test is never a pass.
- Keep English technical documentation and the Chinese overview aligned when scope changes.
- Update documentation in the same PR as behavior or compatibility changes. Link evidence to the exact revision and date.

## Reporting defects

Include the repository commit, `go version`, host OS/architecture, target OS/API, SDK version, the failing command and a minimal redacted log. State whether the failure happened during build, loading or runtime. Never attach a provisioning profile, authentication URL or account-state file.
