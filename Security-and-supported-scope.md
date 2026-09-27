# Security and supported scope

Debuglet v0.2.0 is an alpha for trusted Linux amd64 environments. It is suitable for controlled evaluation and development. It is not a general-purpose sandbox or a production payment system.

## What operators can rely on

- A managed dispatcher authenticates protected API requests and authorizes users to their own data.
- Executors identify their control session to the dispatcher and require both control paths to be live.
- Networked deployments can use TLS and executor client certificates.
- The dispatcher stores results and logs so clients can read completed measurements after a restart.
- The operator controls which destinations an executor permits.

## Important limits

- A debuglet is not strongly isolated from the executor process. It has no host filesystem or ordinary sockets, but it runs without a general CPU, memory, or namespace sandbox.
- The destination policy is an operator control, not evidence that a destination consented to being measured.
- Interrupted measurements are not resumed, and cancellation does not prove remote termination.
- TEST payment bookkeeping moves no money. Blockchain payments are outside the supported profile.
- Account registration and login attempts are not rate-limited. Limit network exposure and use an identity provider or network controls appropriate to your environment.
- Checksums help detect a changed release file. They are not release signatures.

## Operate safely

Keep private keys, account credentials, executor databases, and dispatcher databases readable only by the relevant service account. Restrict API and SSH access, keep a database backup before upgrades, deploy one reviewed release version across the service, and submit a small measurement after every deployment.

The repository's [security policy](https://github.com/netsec-ethz/debuglet/blob/main/SECURITY.md) explains private vulnerability reporting. Report suspected vulnerabilities privately; do not include technical details, credentials, or exploit material in public issues.
