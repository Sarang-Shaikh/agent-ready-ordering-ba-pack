# Agent-ready restaurant ordering: a BA requirements pack

**Problem.** AI agents now order food for people, but most requirement templates assume a human on a website. This pack shows how a Business Analyst specifies a product so a customer's AI agent can discover it, order from it and use loyalty, safely.

**What it is.** A complete, copyable requirements pack for OrderReady, a demo pickup ordering product for one takeaway restaurant, covering six agent protocols.

**Who it is for.** Business Analysts, Product Owners and Product Managers moving into AI agent work. No coding needed for the first three labs.

> Demo product. All targets are proposals. Sample files show shape only. Not security, legal or payments advice.

## Protocols and pinned versions

| Protocol | Job in OrderReady | Pinned version | Spec |
| --- | --- | --- | --- |
| Poppy (Personal Agent Protocol) | Front door: agent identity, customer sign-in, scopes | 1.0 | https://personalagentprotocol.org/docs/1.0/spec |
| UCP (Universal Commerce Protocol) | Shop floor: menu, cart, checkout, order status | 2026-08-25 | https://ucp.dev/specification/overview |
| AP2 (Agent Payments Protocol) | Signed proof of what the customer approved | To confirm with payment provider | https://ap2-protocol.org/specification |
| MCP (Model Context Protocol) | One tool layer used by UCP and Poppy | 2026-07-28 | https://modelcontextprotocol.io/specification/2026-07-28/changelog |
| A2A (Agent2Agent) | Order agent to kitchen and inventory agents | 1.0 | https://a2a-protocol.org/latest/specification/ |
| AG-UI with A2UI | Staff console stream and order cards | AG-UI draft 1.0 | https://docs.ag-ui.com/ |

Last verified: 29 December 2026. These specs changed several times in 2026. Check versions before reuse.

## What is inside

| Folder | Contents | Start here if you want |
| --- | --- | --- |
| `01-context/` | Product summary, protocol map, glossary | The big picture in 10 minutes |
| `02-architecture/` | Architecture diagram, 12-step sequence | To see which protocol sits where |
| `03-requirements/` | Capability matrix, scopes, 12 user stories, NFRs, errors, release plan | The requirements themselves |
| `04-discovery-files/` | Sample `poppy.json`, UCP profile, A2A agent card | To see what gets published |
| `05-wire-examples/` | Five request and response examples | To write test cases |
| `06-labs/` | Nine hands-on labs, about 6 hours | To practise, not only read |
| `07-templates/` | Blank story, matrix, scope and error templates | To copy into your own project |
| `docs/` | How to adapt this pack to your product | To reuse the method |

## Key numbers

- 6 protocols, 2 of them public entry points (Poppy and UCP)
- 5 access tiers, 14 actions, 5 scopes
- 12 user stories across 5 epics
- 14 non-functional requirements, 14 error codes
- 4 releases, 9 labs

## The one idea to take away

A normal API story has one actor. An agent story has three: the customer, the agent acting for them, and the system. Every requirement must say which protocol, which access tier, which scope, and what evidence proves the customer agreed.

## Licence

Documents: CC BY 4.0. Reuse with credit. See `LICENSE`.

Author: Sarang Shaikh
