> **Not yet in production.** This page has changes merged into `development` that are not deployed yet: [diff](https://github.com/rmx-lt/rmx-server-app/compare/production...development).

# Server app

[rmx-server-app](https://github.com/rmx-lt/rmx-server-app) is the production app of the server: a Go backend (telemetry ingest from the mower over MQTT, TimescaleDB storage, REST/WebSocket API) and a React/TypeScript frontend to monitor and control the mower. It runs on the VPS set up by [Server-Infra](Server-Infra).

**Status:** no code yet. Experiments come first in [rmx-server-app-probe](https://github.com/rmx-lt/rmx-server-app-probe).
The mower ↔ backend protocol it will implement is planned in [blade-of-grass#6](https://github.com/rmx-lt/blade-of-grass/issues/6).

## Related pages

- [Server-App-Probe](Server-App-Probe): the diagnostic service that rehearses this stack
- [Server-Infra](Server-Infra): the server it runs on
- [Home](Home): architecture of mower, server and client

## Work

The [Blade of Grass project board](https://github.com/orgs/rmx-lt/projects/1).
