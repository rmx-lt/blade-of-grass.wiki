# Blade of Grass

An open source **robotic lawn mower** project: the mower, a cloud server it talks to, and a client app to watch and control it.

This wiki holds the project's knowledge. Work is planned in issues on the **[Blade of Grass project](https://github.com/orgs/rmx-lt/projects/1)**; the code lives in the [rmx-lt](https://github.com/rmx-lt) repos.

## Components

| Part | Repo | What it is | Wiki |
|---|---|---|---|
| **rmx-server** | [rmx-vps](https://github.com/rmx-lt/rmx-vps) | Server infrastructure: hardened Ubuntu VPS, Docker Compose, Caddy (HTTPS, secure WebSockets), Mosquitto (MQTT over TLS) | [Server](Server) · [Ansible](Server-Ansible) · [Changelog](Server-Changelog) |
| | [rmx-backend-probe](https://github.com/rmx-lt/rmx-backend-probe) | Learning / diagnostic Go service: a minimal MQTT → Postgres → HTTP/WSS stack that rehearses the backend toolchain and tests the server end to end | [Backend-Probe](Backend-Probe) |
| | [rmx-backend](https://github.com/rmx-lt/rmx-backend) | Production Go backend: telemetry ingest, TimescaleDB storage, REST/WebSocket API, serves rmx-client | — |
| **rmx-mower** | [rmx-mower](https://github.com/rmx-lt/rmx-mower) | Mower firmware on the ESP32-P4 board: sensors, motion and blade control, safety | [Mower-Hardware](Mower-Hardware) |
| | [rmx-mower-modem](https://github.com/rmx-lt/rmx-mower-modem) | Comms firmware on the modem board: LTE, MQTT link to the server, link to the P4 | [Mower-Hardware](Mower-Hardware) |
| | [rmx-mower-modem-probe](https://github.com/rmx-lt/rmx-mower-modem-probe) | Learning / diagnostic firmware for the mower's LTE link: ESP32 + SIM7600G-H talking MQTT over TLS and HTTPS to the backend probe | [Modem-Probe](Modem-Probe) · [Knowledge](Modem-Knowledge) |
| **rmx-client** | [rmx-client](https://github.com/rmx-lt/rmx-client) | Client app to monitor and control the mower, served by rmx-backend | — |

What is done, next and planned: the [project board](https://github.com/orgs/rmx-lt/projects/1).

## Architecture

```mermaid
flowchart LR
    mower["rmx-mower<br/>(device)"]
    client["rmx-client<br/>(browser)"]

    subgraph server["rmx-server (VPS)"]
        caddy["Caddy<br/>HTTPS · WSS :443"]
        mqtt["Mosquitto<br/>MQTT over TLS :8883"]
        backend["rmx-backend<br/>(Go)"]
        db[("TimescaleDB")]
    end

    mower <-- "telemetry / commands" --> mqtt
    client <-- "REST API · live updates" --> caddy
    caddy <--> backend
    mqtt <--> backend
    backend <--> db
```

- **Mower ↔ server:** MQTT over TLS. Each mower has its own login and may only use its own topics (`mower/<id>/…`): telemetry, online status (last will), commands and command acknowledgements.
- **Client ↔ server:** HTTPS for the REST API and the client app itself, plus secure WebSockets for live updates. Browsers never talk to the MQTT broker directly.
- **Inside the server:** every service runs in Docker. The database sits on an internal network that only the backend can reach.
- **Safety lives on the mower.** It stops by itself if the connection or command acknowledgements are lost, and never relies on the server to stop the blades.

## Public endpoints

| Endpoint | Protocol | Purpose |
|---|---|---|
| `https://rmx.lt` | HTTPS | Website / client app |
| `https://api.rmx.lt` | HTTPS, WSS | Backend API and live updates |
| `mqtt.rmx.lt:8883` | MQTT over TLS | Mower connections (login required) |

## Local layout

The component repos are cloned inside the blade-of-grass repo folder (its `.gitignore` excludes them); this wiki is cloned next to it:

```
blade-of-grass.wiki/       ← this wiki (git clone https://github.com/rmx-lt/blade-of-grass.wiki.git)
blade-of-grass/            ← meta repo
├── rmx-server/
│   ├── rmx-vps/
│   ├── rmx-backend-probe/
│   └── rmx-backend/
├── rmx-mower/
│   ├── rmx-mower-modem/
│   └── rmx-mower-modem-probe/
└── rmx-client/
```

## Editing this wiki

The wiki is a git repo: `git clone https://github.com/rmx-lt/blade-of-grass.wiki.git`, edit the Markdown pages, commit and push (or use the web editor). Page names are file names; link pages as `[text](Page-Name)`. Mark facts measured on hardware with what was verified and when, as the modem pages do.

Tasks and open questions don't go here: they are issues on the [project](https://github.com/orgs/rmx-lt/projects/1).

## License

Code and documentation are licensed under [Apache-2.0](https://github.com/rmx-lt/blade-of-grass/blob/development/LICENSE).
