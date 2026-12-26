# Security reporting

For sensitive findings, use this repository's GitHub private vulnerability reporting feature when it is available. Do not put exploit details affecting real users, credentials or private account data in a public issue. If private reporting is unavailable, open a minimal issue asking for a private contact without technical exploit details.

Identify the source revision and affected build. Describe prerequisites, impact and a minimal reproducible case. If relevant, include the compiler identity, SDK/API, architecture and the library digest from the [build receipt](docs/build.md#windows-native-build).

Remove login URLs, auth keys, device and tailnet identifiers, node state, private paths, signing data and raw diagnostic traces. Use synthetic inputs in reproductions. Keep a report private even when a log looks harmless until you have checked its contents.

For ordinary build or integration failures, use the [contributor guide](CONTRIBUTING.md).

The project is a community preview and has no guaranteed response-time SLA.

Upstream Go/Tailscale vulnerabilities should also follow the relevant upstream security reporting process. Keeping a downstream version number current does not alone establish that all applicable security fixes are present.
