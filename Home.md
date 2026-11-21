# Pilot Connector · Wiki

**English** | [中文](Home.zh-CN)

A **blind** cloud relay: it forwards WebSocket frames by room, stores no messages and holds no end-to-end keys. Its only reason to exist is "phone and computer are not on the same network, but both sides need to find each other". You do not have to trust the vendor — deploy your own.

[![CI](https://github.com/yunjianmanbu/pilot-connector/actions/workflows/ci.yml/badge.svg)](https://github.com/yunjianmanbu/pilot-connector/actions/workflows/ci.yml)

## Deploy

```bash
# Linux / macOS: install and register as a system service in one line
curl -fsSL https://download.medpilot.cc/pilot/connector/install.sh | sudo bash
```

On Windows use `install.ps1`; running it by hand is just `node server.mjs`. Details (port, BIND, reverse proxy, TLS) are in the [README](https://github.com/yunjianmanbu/pilot-connector#readme).

## How it stays blind

- The clients negotiate the end-to-end key **between phone and computer**; the relay only sees a room id and ciphertext frames.
- The relay parses no content, writes nothing to disk and logs no messages.
- So **replacing the relay loses no data**, and you never have to trust the operator.

## Operating notes

| Item | Detail |
| --- | --- |
| Port | `8787` by default; `PORT` / `BIND` / `WS_PATH` are configurable |
| Health check | `GET /healthz` (also reports `sources` and `blockedSources`) |
| Room cap | `MAX_ROOMS`, 10000 by default |
| Abuse levers | `MAX_CONNECTIONS_PER_IP` (64 by default, `0` disables), `RELAY_BLOCK_IPS` |
| License | Apache-2.0 — self-hosting, even commercially, needs no extra permission (keep `NOTICE`) |

## Where to report something

- Deployment problems → [Issues](https://github.com/yunjianmanbu/pilot-connector/issues/new/choose)
- Questions → [Discussions](https://github.com/yunjianmanbu/pilot/discussions)
- Security vulnerability → [SECURITY.md](https://github.com/yunjianmanbu/pilot-connector/blob/main/SECURITY.md)
