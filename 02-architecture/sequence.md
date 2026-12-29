# Sequence: a signed-in customer's agent places a pickup order

The order touches all six protocols in 12 steps. The customer acts twice: once to sign in (step 5) and once to approve payment (step 9).

| Step | Action | Protocol | What happens | Tier |
| --- | --- | --- | --- | --- |
| 1 | Discover | Poppy | The agent fetches `/.well-known/poppy.json` and learns the scopes and the UCP pointer. | T0 |
| 2 | Discover | UCP | The agent fetches `/.well-known/ucp` and learns the MCP endpoint, capabilities and payment handlers. | T0 |
| 3 | Identify | Poppy | The agent opens a session with a signed token naming itself. | T1 |
| 4 | Browse | UCP over MCP | The agent searches the menu and builds a cart. | T1 |
| 5 | Sign in | Poppy | The customer signs in on OrderReady's page and grants `poppy:read` and `orderready.checkout:manage`. | T3 |
| 6 | Personalise | Poppy | The agent reads the saved usual and stamp balance. | T3 |
| 7 | Check capacity | A2A | The order agent sends a task to the kitchen agent and inventory agent, and gets slots and stock back. | Internal |
| 8 | Prepare checkout | UCP | The agent receives the final cart, total and pickup slot. | T3 |
| 9 | Approve | AP2 | The customer approves the exact cart. A Cart Mandate is signed. | T4 |
| 10 | Pay | UCP and AP2 | The payment provider verifies the mandate and authorises payment. | T4 |
| 11 | Fulfil | A2A, AG-UI | A kitchen ticket is created and the order card streams to the staff console. | Internal |
| 12 | Confirm and track | UCP, Poppy | The agent receives the order number, then polls status until ready for pickup. | T2 |

Every step writes one audit record: timestamp, agent ID, customer ID, protocol, action, scope used, outcome.

Wire-level examples for steps 1, 2, 5, 7 and 8 to 10 are in `05-wire-examples/`.
