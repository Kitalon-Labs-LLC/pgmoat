---
'pgmoat': patch
---

Updates the bundled MCP SDK (`@modelcontextprotocol/node` 2.1.2, `@modelcontextprotocol/server` 2.4.0) and moves `@hono/node-server` to 2.x, which fixes GHSA-rmxm-3fg6-px4f. pgmoat does not use the affected `serveStatic` helper, so it was not exploitable through pgmoat.
