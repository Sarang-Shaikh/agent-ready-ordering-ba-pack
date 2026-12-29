# Protocol map

Six protocols, each with one job. Sort them by who is talking to whom.

| Protocol | Who talks to whom | Job in OrderReady | Discovery artefact | BA analogy |
| --- | --- | --- | --- | --- |
| Poppy | Customer's agent to the company | Identify the agent, sign the customer in, grant scopes | `/.well-known/poppy.json` | "Log in with Google", but for agents |
| UCP | Agent to merchant | Menu search, cart, pickup checkout, promo codes, order status | `/.well-known/ucp` | Checkout API standard |
| AP2 | Agent, merchant and payment rails | Signed proof of what the customer approved | Carried inside UCP checkout | SCA evidence for agents |
| MCP | Agent to tools and data | One server exposing menu, order and loyalty tools | Tool list returned by the server | Universal API adapter |
| A2A | Agent to agent | Order agent delegates to kitchen and inventory agents | `/.well-known/agent-card.json` | B2B integration between systems |
| AG-UI with A2UI | Agent to the user's screen | Staff console: live events and generated order cards | None, internal app | Front-end contract |

## How they connect

1. Poppy's file points agents to the UCP profile. Live Shopify stores publish this same pattern.
2. UCP runs over the MCP server.
3. AP2 mandates travel with the UCP checkout.
4. A2A and AG-UI never face the public.

## Acronym traps

- **ACP** means three things: IBM's Agent Communication Protocol (merged into A2A), Agent Client Protocol (agents inside code editors), and Agentic Commerce Protocol (OpenAI and Stripe checkout). Always ask which one.
- **A2UI versus AG-UI:** A2UI is what to draw (widgets). AG-UI is how events reach the screen.
- **UCP versus ACP (commerce):** UCP is Google and Shopify. ACP is OpenAI and Stripe. Reaching both audiences can mean supporting both.

Last verified: 29 December 2026.
