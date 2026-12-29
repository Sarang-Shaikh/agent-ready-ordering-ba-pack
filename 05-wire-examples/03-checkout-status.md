# 3. Checkout status

The checkout status tells the agent what to do next. The three statuses map directly to acceptance criteria.

| Status returned | Meaning | OrderReady rule |
| --- | --- | --- |
| `incomplete` | Something is missing, with a message saying what | Pickup slot not chosen yet |
| `ready_for_complete` | Everything is present; buyer confirmation still needed | Show exact cart and total for approval (US-03) |
| `requires_escalation` | The buyer must finish on the merchant's own page, at `continue_url` | Used for stamp redemption and first-time standing orders |

```
{
  "ucp": { "version": "2026-08-25", "status": "success" },
  "id": "chk_7f3a9e",
  "status": "ready_for_complete",
  "currency": "AUD",
  "totals": [ { "type": "total", "display_text": "Total", "amount": 4290 } ]
}
```

## Two details to carry into requirements

1. Amounts are in minor units. 4290 means $42.90.
2. Business failures such as sold out or payment declined come back as a normal response with a `messages` list, not as a transport error. Test cases must read the message, not the HTTP code.

Sources: https://shopify.dev/docs/agents/get-started/complete-checkout and https://developers.google.com/merchant/ucp/guides/overview/mcp-transport
