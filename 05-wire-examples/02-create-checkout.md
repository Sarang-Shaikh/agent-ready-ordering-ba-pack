# 2. Create a checkout

UCP over MCP is one JSON-RPC call named `create_checkout`. The agent states who it is in `meta`.

Shape from Shopify's agent docs (https://shopify.dev/docs/agents/get-started/checkout) and the MCP 2026-07-28 release notes (https://blog.modelcontextprotocol.io/posts/2026-07-28/).

```
POST /ucp/mcp HTTP/1.1
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: create_checkout

{
  "jsonrpc": "2.0", "id": 3, "method": "tools/call",
  "params": {
    "name": "create_checkout",
    "arguments": {
      "checkout": {
        "currency": "AUD",
        "line_items": [ { "quantity": 1, "item": { "id": "family-meal-8pc" } } ]
      },
      "meta": { "ucp-agent": { "profile": "https://agent.example/profile.json" } }
    }
  }
}
```

## BA checks

- Each request is self-contained. No session to set up first.
- The agent's profile URL is how OrderReady knows which agent is calling and what it supports.
- Item IDs come from the menu search, never free text.
