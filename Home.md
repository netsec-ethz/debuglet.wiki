
Debuglet runs small WebAssembly programs for network measurements. A **dispatcher** accepts jobs and stores results; **executors** run the programs within their configured time and bandwidth budgets. The project ships a CLI (`dbl`), a Go client SDK, a WASI debuglet SDK, and example measurements.

This Wiki is a concise map for users and operators. Living documentation in the [repository](https://github.com/netsec-ethz/debuglet/tree/main) is the authoritative reference.

## Choose a path

| You want to… | Start here |
| --- | --- |
| Try Debuglet locally | [Getting Started](Getting-Started) |
| Submit measurements or use the API | [Using Debuglet](Using-Debuglet) |
| Run an executor | [Operating an Executor](Operating-an-Executor) |
| Run a dispatcher | [Operating a Dispatcher](Operating-a-Dispatcher) |
| Deploy or upgrade a service | [Deployment and Upgrades](Deployment-and-Upgrades) |
| Understand the components and data flow | [Architecture](Architecture) |
| Contribute code or publish a release | [Development and Releases](Development-and-Releases) |

## Supported scope

The latest release targets Linux amd64. The local demo needs no service or login. Remote deployments require authentication and transport security. Debuglet is an alpha: read the [security model and limits](https://github.com/netsec-ethz/debuglet/wiki/Security-and-supported-scope) before operating it on a network you do not fully control.

## Key links

- [Latest release](https://github.com/netsec-ethz/debuglet/releases/latest)
- [Installation guide](https://github.com/netsec-ethz/debuglet/blob/main/README-install.md)
- [CLI reference](https://github.com/netsec-ethz/debuglet/blob/main/docs/cli.md)
- [HTTP API and OpenAPI contract](https://github.com/netsec-ethz/debuglet/blob/main/docs/api.md)
- [Report a vulnerability](https://github.com/netsec-ethz/debuglet/security/advisories/new)
