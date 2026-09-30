
Debuglet supports two separate shapes:

| Profile | Purpose | Network and credentials |
| --- | --- | --- |
| Local TEST | Demo, development, and acceptance checks on one machine | Loopback-only; no credentials or TLS |
| Authenticated deployment | A dispatcher and remote executors on machines you operate | TLS, executor credentials, user authentication |

Use the Ansible deployment files for the authenticated profile. They consume operator-supplied inventory and secrets; inventories, private keys, generated certificates, and host-specific values do not belong in the repository.

## Safe deployment sequence

1. Build or download one versioned release payload and verify its checksums.
2. Back up the dispatcher database and retain the previous package.
3. Apply the explicit database migration for that release.
4. Deploy and restart the dispatcher, then verify `/version`.
5. Deploy executors, one host at a time when practical, and verify each reports ready.
6. Submit a small TEST measurement and check its logs and terminal state.

Production executor deployment is intentionally manual. CI validates source and artifacts; a private environment with network access to the hosts should execute Ansible after a human approves the target and version.

## Rollback and recovery

Keep a known-good package and an offline pre-upgrade copy of each database and its existing `-wal`/`-shm` companions. Use the upgrade procedure from the target version. The current source [upgrade playbook](https://github.com/netsec-ethz/debuglet/blob/main/deploy/ansible/upgrade-database.yml) stages the selected package, checks state and free space, stops the service, and takes this backup before migration. It activates the new executable only after migration succeeds. If migration fails, leave the service stopped; earlier migrations may already have committed. Diagnose the reported version and retry with the same candidate, or restore the complete offline backup before restarting the previous package. Never combine an old database with newer WAL companions. Foreground local-role state is package-bound; changing its version metadata is not an upgrade procedure. Do not point an older daemon at a newer database unless its release documentation explicitly supports the downgrade. An interrupted executor run is quarantined rather than resumed; inspect its state and logs after the executor returns.

See [deployment inputs](https://github.com/netsec-ethz/debuglet/blob/main/deploy/README.md), [state and upgrade reference](https://github.com/netsec-ethz/debuglet/blob/main/docs/operations/configuration.md#state-and-upgrades), and [systemd deployment](https://github.com/netsec-ethz/debuglet/tree/main/deploy/ansible).

For port, executor connection, OAuth, readiness or state-version failures, start
with the [troubleshooting guide](https://github.com/netsec-ethz/debuglet/blob/main/docs/operations/troubleshooting.md)
for the package you installed.
