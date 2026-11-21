# Pilot Connector 中继器 · Wiki

[English](Home) | **中文**

一个**盲转发**的云端中继：按房间转发 WebSocket 帧，不存消息、不持端到端密钥。它存在的唯一理由是
「手机和电脑不在同一个网络时，两边能互相找到」。你可以不信任官方，自己部署一个。

[![CI](https://github.com/yunjianmanbu/pilot-connector/actions/workflows/ci.yml/badge.svg)](https://github.com/yunjianmanbu/pilot-connector/actions/workflows/ci.yml)

## 部署

```bash
# Linux / macOS，一行装好并注册为系统服务
curl -fsSL https://download.medpilot.cc/pilot/connector/install.sh | sudo bash
```

Windows 用 `install.ps1`；手动跑就是 `node server.mjs`。细节（端口、BIND、反向代理、TLS）见
[README 中文](https://github.com/yunjianmanbu/pilot-connector/blob/main/README.zh-CN.md)。

## 它是怎么做到「盲」的

- 客户端在**手机与电脑之间**协商端到端密钥，中继只看到房间号与密文帧；
- 中继不做内容解析、不落盘、不记录消息；
- 因此**换掉中继不会丢数据**，也不需要你信任中继运营者。

## 运维要点

| 项 | 说明 |
| --- | --- |
| 端口 | 默认 `8787`，`PORT` / `BIND` / `WS_PATH` 可改 |
| 健康检查 | `GET /healthz`（同时报告 `sources` 与 `blockedSources`） |
| 房间上限 | `MAX_ROOMS`，默认 10000 |
| 反滥用开关 | `MAX_CONNECTIONS_PER_IP`（默认 64，`0` 关闭）、`RELAY_BLOCK_IPS` |
| 许可证 | Apache-2.0，自己托管、甚至商业托管都无需额外授权（保留 `NOTICE` 即可） |

## 出问题该在哪说

- 部署遇到问题 → [Issues](https://github.com/yunjianmanbu/pilot-connector/issues/new/choose)
- 提问 → [Discussions](https://github.com/yunjianmanbu/pilot/discussions)
- 安全漏洞 → [SECURITY.md](https://github.com/yunjianmanbu/pilot-connector/blob/main/SECURITY.md)
