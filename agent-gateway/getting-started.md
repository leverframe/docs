---
title: Getting started
description: First boot of @leverframe/mcp-bridge — zero-config health-only mode, then point servers.json at a real stdio MCP server
sidebar_position: 1
---

<!-- sources: mcp-bridge/README.md, mcp-bridge/src/config.js (stub — full docs body is a follow-up) -->

# Getting started

## Zero-config boot

```bash
npx @leverframe/mcp-bridge
```

No `servers.json` in your working directory? The bridge starts anyway in
health-only mode (it logs `(servers: none)` and serves `/health`).

Proof it is alive:

```bash
curl http://localhost:5555/health
# {"status":"ok","servers":[]}
```

## Add a server

Create a `servers.json` in your working directory and point it at any stdio
MCP server (see `servers.example.json` in the repo). A `SERVERS_JSON` env var
containing the same JSON takes precedence over the file.

## Configuration

| Env            | Meaning                                              | Default   |
| -------------- | ---------------------------------------------------- | --------- |
| `BRIDGE_PORT`  | listen port                                          | `5555`    |
| `BRIDGE_HOST`  | bind host                                            | `0.0.0.0` |
| `SERVERS_JSON` | inline server config JSON (wins over `servers.json`) | —         |

⚠️ The default bind is `0.0.0.0` on an unauthenticated API — keep the port
private (loopback, tailnet, or firewall) unless you know what you are doing.
