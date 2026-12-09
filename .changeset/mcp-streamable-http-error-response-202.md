---
"agents": patch
---

`McpAgent` over Streamable HTTP answers a POST that carries only JSON-RPC error responses with `202 Accepted`, as it already does for result responses, instead of holding the request open.
