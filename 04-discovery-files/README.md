# Discovery files

Three files make OrderReady findable. **They show shape only.** Field names must be checked against each pinned spec before build, and none of these has been run through an official validator yet (that is Lab 5).

| File | Published at | Protocol | Spec section to check |
| --- | --- | --- | --- |
| `poppy.json` | `/.well-known/poppy.json` | Poppy 1.0 | Section 3, Discovery: https://personalagentprotocol.org/docs/1.0/spec |
| `ucp.json` | `/.well-known/ucp` | UCP 2026-08-25 | Business profile: https://ucp.dev/specification/overview |
| `agent-card.json` | `/.well-known/agent-card.json` on the kitchen agent, internal network only | A2A 1.0 | Agent Card: https://a2a-protocol.org/latest/specification/ |

## Reading notes

- `poppy.json` follows the pattern live Shopify stores publish: scopes with hints, and an agent channel of type `ucp` pointing to the UCP profile. Compare with https://www.allbirds.com/.well-known/poppy.json
- `ucp.json` lists pickup-only fulfilment, so the fulfilment capability returns pickup slots and no shipping options. Compare with https://www.allbirds.com/.well-known/ucp
- The agent card is internal. External agents never see it.

Last verified: 29 December 2026.
