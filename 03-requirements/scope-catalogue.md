# Scope catalogue

Five scopes: the two Poppy base scopes and three custom ones for actions that cannot be undone.

| Scope | Grants | Hint to the agent | Default expiry |
| --- | --- | --- | --- |
| `poppy:read` | Order history, saved usual, stamp balance, order status | Reversible, personal data | 90 days |
| `poppy:write` | Change pickup time, save a usual | Reversible, personal data | 30 days |
| `orderready.checkout:manage` | Prepare a checkout as the signed-in customer; the customer completes payment | Irreversible, personal data | 30 days |
| `orderready.loyalty:redeem` | Spend stamps on a free item, with approval each time | Irreversible | 30 days |
| `orderready.standing_order:manage` | Place repeat orders inside a customer-set cap | Irreversible, needs Intent Mandate | Until revoked, reviewed every 90 days |

## Rules

1. An agent never receives a scope it did not request.
2. The customer sees each scope in plain words before granting, and can decline each one separately.
3. Revoking any scope takes effect within 60 seconds.
4. Fields returned under `poppy:read` exclude phone, email and full payment detail.
