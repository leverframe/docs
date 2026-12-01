---
slug: /
title: agent-gateway
description: MCP over plain REST — stdio bridge, fleet gateway, and heartbeat monitor in one Node service
sidebar_position: 5
---

<!-- sources: README.md, mcp-bridge/README.md, package.json (stub — full docs body is a follow-up) -->

# agent-gateway

agent-gateway is a Node service that makes stdio MCP servers callable over plain
HTTP/REST, with a fleet gateway (Discord + platform plugins), a message journal,
and a heartbeat monitor built in.

The runnable npm package is
[@leverframe/mcp-bridge](https://www.npmjs.com/package/@leverframe/mcp-bridge)
(v1.0.2):

```bash
npx @leverframe/mcp-bridge
```

Start here:

- [Getting started](./getting-started) — first boot, health check, first server
- [npm package ↗](https://www.npmjs.com/package/@leverframe/mcp-bridge)
- [GitHub repo ↗](https://github.com/leverframe/agent-gateway)

License: MIT (see the repo [`LICENSE`](https://github.com/leverframe/agent-gateway/blob/master/LICENSE)).
