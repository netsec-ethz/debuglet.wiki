# Operating a Dispatcher

A dispatcher exposes the HTTP API, stores accounts and measurement results, schedules jobs, and coordinates executors. It owns persistent SQLite state and must be backed up before an upgrade.

## Service checklist

- Bind network listeners only for the authenticated deployment profile.
- Terminate TLS at the dispatcher or a reverse proxy that verifies the backend certificate.
- Keep the dispatcher database, TLS private key, signing material, and identity-provider secrets readable only by the service account.
- Register executors with distinct stable IDs and verify their readiness after every dispatcher restart.
- Back up the database before a version or schema migration.

## Verify a deployment

From a trusted client, check the service and executors:

```sh
curl --cacert ca.crt https://dispatcher.example/version
dbl --dispatcher research nodes
```

`/version` reports the binary version, the HTTP API contract version, and the executor control protocol version separately. A healthy dispatcher is not sufficient: verify that the expected executors are listed and ready.

## Authentication

The loopback-only local profile is the only credential-free mode. A managed dispatcher authenticates every non-public operation and authorizes access to the account that owns the resource or to an operator. Native clients use account keys; the browser console may offer an external identity provider when configured.

Read the [configuration reference](https://github.com/netsec-ethz/debuglet/blob/v0.2.0/docs/configuration.md), [API authorization matrix](https://github.com/netsec-ethz/debuglet/blob/v0.2.0/docs/API.md), and [security model](https://github.com/netsec-ethz/debuglet/blob/v0.2.0/docs/SECURITY.md) before changing authentication or exposure.
