# Glossary

43 terms a BA meets in agent protocol work.

| Term | Meaning |
| --- | --- |
| A2A | Agent2Agent protocol. Lets agents discover each other and hand over tasks as peers. |
| A2UI | Generative UI specification. An agent returns interface widgets instead of text only. |
| Access tier | The level of trust a caller has reached, from anonymous (T0) to per-action approval (T4). |
| Account token | Poppy's long-lived token for future sessions, like a refresh token. |
| Agent card | A2A discovery file describing an agent's skills, endpoint and security. |
| AG-UI | Agent-User Interaction protocol. One request in, an ordered stream of typed events out. |
| Allow list / block list | Lists of agent client IDs that are permitted or refused. |
| AP2 | Agent Payments Protocol. Uses signed mandates to prove what a user authorised. |
| Artifact (A2A) | The output a remote agent returns for a task. |
| Capability (UCP) | A named feature a merchant supports, such as checkout, fulfillment or discount. |
| Capability matrix | BA artefact: each action mapped to protocol, minimum tier and reversibility. |
| Cart Mandate | AP2 record of the customer's approval of one exact cart and total. |
| Client ID | The identifier of the agent software. In Poppy it is a URL with published keys. |
| Company agent | A company's own AI agent that a personal agent can talk to. |
| Conformance suite | Official tests that check an implementation follows the spec. |
| continue_url | UCP link to the merchant's own page where the buyer finishes a step. |
| Discovery file | A JSON file at a fixed /.well-known/ address that tells agents what is offered. |
| DPoP | Proof of possession. Binds a token to the agent's key so a stolen token is useless. |
| Escalation | Handing a step back to the human on the merchant's own page. |
| Human in the loop | A person must confirm before the action completes. |
| Human not present | The agent acts later without the user watching, within pre-agreed limits. |
| Identity linking | UCP's OAuth step that connects an agent session to a customer account. |
| Idempotency key | A unique value so a retried request is not processed twice. |
| Intent Mandate | AP2 record of standing limits (budget, frequency) for human-not-present orders. |
| JSON-RPC | A simple request and response message format used by MCP and A2A. |
| Mandate | A tamper-evident, signed record of a user's instruction. |
| MCP | Model Context Protocol. Connects an agent to tools, data and prompts. |
| Minor units | Money as whole cents. 4290 means $42.90. |
| Negotiation (UCP) | The merchant picks version and capabilities both sides support. |
| OAuth | The standard for delegated sign-in without sharing a password. |
| Payment handler | A payment method the merchant accepts, such as a wallet or card processor. |
| Payment Mandate | AP2 credential passed to issuers and networks with the authorisation. |
| Personal agent | Software acting for one user, such as Muse, Gemini or ChatGPT. |
| Poppy | Personal Agent Protocol. How a customer's agent identifies itself and gets permission. |
| Prompt injection | Hidden instructions in data that try to steer an agent. |
| Reason code | A machine-readable code that explains a failure. |
| Scope | A named permission a customer grants, such as poppy:read. |
| Scope hint | Metadata telling the agent whether a scope is irreversible or touches personal data. |
| Session token | Poppy's short-lived token for one session. |
| Task (A2A) | A unit of work with a lifecycle: submitted, working, input required, completed, failed. |
| Tool (MCP) | A function an MCP server exposes for an agent to call. |
| UCP | Universal Commerce Protocol. Standard for agent discovery, cart, checkout and orders. |
| Verifiable credential | A signed digital statement that anyone can check. |
