# Development and Releases

## Develop and contribute

The supported development platform is Linux amd64 with the pinned Go toolchain and the standard build tools listed in [CONTRIBUTING.md](https://github.com/netsec-ethz/debuglet/blob/v0.2.0/CONTRIBUTING.md). The routine checks are:

```sh
make ci-test
make ci-vet
make ci-build
make ci-package
make ci-local
```

Run focused package tests while changing code, then use the full set before opening a pull request. Generated protocol and SQL code must be regenerated and committed when their source changes. See the [CI guide](https://github.com/netsec-ethz/debuglet/blob/v0.2.0/docs/ci.md) and [architecture guide](Architecture) for ownership boundaries.

## Releases

Debuglet follows semantic versioning and keeps release notes in [CHANGELOG.md](https://github.com/netsec-ethz/debuglet/blob/v0.2.0/CHANGELOG.md). A release tag must point at a reviewed, tested `main` commit. Build the package from a clean checkout, verify its checksum manifest, publish the three release files, and then deploy only through the explicit upgrade procedure.

Do not equate a GitHub release with a production rollout. Deployment requires a separate, reviewed action in the environment that can reach the hosts, plus post-deploy health and measurement verification.

Open an issue for bugs, features, and operator documentation gaps. Report vulnerabilities privately using the [security policy](https://github.com/netsec-ethz/debuglet/security/policy).
