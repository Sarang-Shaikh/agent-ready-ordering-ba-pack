# Architecture

![OrderReady architecture](architecture.svg)

The two highlighted boxes are the only public entry points: the agent identifies itself through Poppy, then shops through UCP. Both call one MCP server, which hands orders to the internal order agent. A2A and AG-UI run only inside OrderReady.

| Zone | Components | Reachable by external agents |
| --- | --- | --- |
| Outside | Customer, personal agent, payment provider | n/a |
| Public edge | Poppy, UCP, AP2 check, MCP server | Yes |
| Internal | Order agent, kitchen agent, inventory agent, staff console | No |
| Core | Menu and stock, orders, loyalty, accounts | No |

See `sequence.md` for one order moving through all of it.
