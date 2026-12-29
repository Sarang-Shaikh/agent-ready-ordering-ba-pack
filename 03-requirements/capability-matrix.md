# Capability matrix

Each action has one minimum tier. Anything that moves money or spends stamps needs T4.

## Access tiers

| Tier | Who | How it is established |
| --- | --- | --- |
| T0 Anonymous | Any agent, no identity | No token |
| T1 Identified session | Agent has declared who it is, no customer sign-in | Poppy session token |
| T2 Signed-in read | Customer signed in and granted read | Scope `poppy:read` |
| T3 Signed-in write | Customer granted write | Scope `poppy:write` or a custom scope |
| T4 Per-action approval | Customer confirms this one action | Approval on OrderReady's own page, plus AP2 mandate for payment |

## Actions

| Action | Protocol | Minimum tier | Reversible | Story |
| --- | --- | --- | --- | --- |
| Read opening hours, address, allergen policy | UCP | T0 | Yes | US-02 |
| Search and view menu, prices, stock | UCP | T0 | Yes | US-02 |
| Build a cart, get pickup slots | UCP | T1 | Yes | US-03 |
| Apply a public promo code | UCP | T1 | Yes | US-04 |
| Guest checkout (pay now, pickup) | UCP and AP2 | T1 plus T4 | No | US-03 |
| View order history and saved usual | Poppy | T2 | Yes | US-07 |
| View stamp balance | Poppy | T2 | Yes | US-08 |
| Track status of own order | Poppy | T2 | Yes | US-03 |
| Reorder a past order | Poppy and UCP | T3 plus T4 | No | US-07 |
| Redeem stamps for a free item | Poppy | T3 plus T4 | No | US-08 |
| Change pickup time before prep starts | Poppy | T3 | Yes | US-12 |
| Cancel order before prep starts | Poppy | T3 plus T4 | No | US-12 |
| Standing order within a spend cap | Poppy and AP2 | T3 with an Intent Mandate | No | US-05 |
| Request a refund | Not offered to agents in release 1 | None | No | n/a |
