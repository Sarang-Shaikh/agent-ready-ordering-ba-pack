# Product summary

OrderReady is a pickup ordering product for a single takeaway restaurant that lets a customer's AI agent browse the menu, place and pay for an order, reorder a usual, and use loyalty stamps, without the customer opening the website.

> Demo product. All targets are proposals. Sample files show shape only. Not security, legal or payments advice.

| Item | Definition |
| --- | --- |
| Venue | One takeaway restaurant, pickup only |
| Catalogue | About 40 menu items with options (size, sides, sauces), combos, daily stock |
| Loyalty | Stamp card: 1 stamp per order over $15, 10 stamps = 1 free item |
| Channels today | Website and counter |
| Channels added | Personal AI agents (Poppy), AI shopping surfaces (UCP), internal agents (A2A), staff console (AG-UI) |

## Scope

**In scope:** menu discovery, cart, pickup checkout, promo codes, order status, reorder, loyalty balance and redemption, kitchen capacity check, stock-out handling, staff console.

**Out of scope for release 1:** delivery, multi-venue, table booking, catering quotes, refunds initiated by an agent, gift cards.

## Proposed success metrics (90 days after launch)

| Metric | Target |
| --- | --- |
| Agent-originated orders as share of online orders | 5% or more |
| Agent order accuracy (items and options match the request) | 99% or more |
| Agent checkout completion rate | 70% or more |
| Unauthorised write actions | 0 |
| Discovery file response time, p95 | Under 500 ms |
| Time from order placed to kitchen ticket | Under 5 seconds |

## Actors

| Actor | Type | Role |
| --- | --- | --- |
| Customer | Person | Owns the account, grants and revokes agent access, approves payments |
| Personal agent | External AI | Acts for one customer (for example Meta Muse, Gemini, ChatGPT) |
| Order agent | OrderReady AI | Validates orders, talks to kitchen and inventory agents |
| Kitchen agent | OrderReady AI | Returns prep time and capacity for a pickup slot |
| Inventory agent | OrderReady AI | Returns stock and marks items sold out |
| Staff member | Person | Watches the console, overrides or cancels orders |
| Payment provider | External system | Authorises and captures payment, verifies mandates |
