# Errors and fallbacks

Every failure returns a machine-readable reason code, so the agent can explain it to the customer instead of guessing.

| Situation | Reason code | What the agent is told | Fallback |
| --- | --- | --- | --- |
| Scope missing | `scope_required` | Which scope is needed | Agent asks the customer to grant it |
| Approval missing or expired | `approval_required` | Approval link and expiry | Customer approves on OrderReady's page |
| Cart changed after approval | `approval_void` | What changed | New approval requested |
| Item sold out | `item_unavailable` | Item and listed substitutes | Agent offers substitutes |
| Slot no longer free | `slot_unavailable` | Next three slots | Agent rebooks |
| Outside opening hours | `venue_closed` | Next opening time | Agent offers a later slot |
| Promo code invalid | `discount_invalid` | Reason (expired, in store only, already used) | Cart unchanged |
| Not enough stamps | `loyalty_insufficient` | Balance and stamps needed | Order continues without redemption |
| Payment declined | `payment_declined` | Generic decline, no card detail | Customer chooses another method |
| Kitchen agent timeout | Internal only | Not exposed | Default prep time plus 10 minutes, logged |
| Agent on block list | `agent_not_permitted` | Access not available | None |
| Unsupported protocol version | `version_unsupported` | Supported versions | Agent retries with a supported version |
| Agent ordering paused | `temporarily_unavailable` | Retry after time | Website and counter stay open |
| Rate limit hit | `rate_limited` | Retry after seconds | Agent waits |

Note: the reason codes are OrderReady's own names. In UCP, business failures return a normal response carrying a `messages` list, not a transport error. Map each code above to a UCP message when building. See `05-wire-examples/03-checkout-status.md`.
