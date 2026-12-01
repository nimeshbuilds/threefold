# Threefold security policy

Report vulnerabilities through the [central private report form](https://github.com/nimeshbuilds/.github/security/advisories/new) and name the affected repository (nimeshbuilds/threefold). If the affected Nimesh Builds repository offers **Security → Report a vulnerability**, that private reporting channel may also be used.

Please do not open a public issue for a suspected credential leak, authorization bypass, or exploitable vulnerability. Do not include exploit details, credentials, or private cluster data in a public issue or discussion. Only investigate systems you own or have permission to test.

Include the affected commit or version, a minimal reproduction using synthetic data, the expected boundary, and the observed impact. Identify the surface involved: the local macOS desktop app, a Claude, ChatGPT, or Gemini mode, a coding-agent session in a project folder, provider API usage, or a packaged release. Remove API keys, tokens, private prompts and results, account identifiers, and local files before sending a report. Do not test against other people's accounts or services.

## Supported code

This project is in early development. Security fixes target the current default branch. Older snapshots and published releases do not have a separate maintenance commitment.

Maintainers will review reports and coordinate remediation and disclosure where applicable. No fixed response or resolution time is promised.
