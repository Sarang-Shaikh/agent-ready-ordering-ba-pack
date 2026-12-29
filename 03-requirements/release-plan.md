# Release plan, risks, assumptions, open questions

## Release slices

Four releases, each shippable on its own, ordered from lowest risk to highest.

| Release | Adds | Stories | Exit measure |
| --- | --- | --- | --- |
| R1 Discoverable | Both discovery files, menu search, read-only | US-01, US-02 | Files validate; first agent menu query logged |
| R2 Orderable | Cart, pickup checkout with approval, promo codes, staff console | US-03, US-04, US-10, US-11, US-12 | 20 test orders, 99% accuracy |
| R3 Personal | Sign-in, history, reorder, stamps view and redemption, revoke | US-06, US-07, US-08, US-09 | Revocation within 60 seconds in test |
| R4 Autonomous | Standing orders with spend cap | US-05 | Zero orders outside mandate limits in 30 days |

## Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Specs change (Poppy 1.1 draft is open) | Rework | Pin versions, isolate protocol code behind one adapter per protocol |
| Wrong order placed by an agent | Refund cost, trust | Exact-cart approval, no automatic substitution |
| Prompt injection through menu or notes fields | Unauthorised action | NFR-03, per-action approval for anything irreversible |
| Payment provider does not support AP2 mandates yet | R2 blocked | Fall back to customer completing payment on OrderReady's page |
| Agent traffic floods the kitchen at peak | Late orders | Kitchen agent caps slots; staff pause control |
| Dispute over who authorised an order | Chargeback | Mandate reference and audit log per order |

## Assumptions

- The venue already has an online menu, customer accounts and a card payment provider.
- Pickup only; no delivery partner.
- One currency (AUD) and one tax treatment (GST inclusive pricing).

## Open questions

- [ ] Which payment provider, and which AP2 version does it support?
- [ ] Is the venue on a platform (Shopify, Square, WooCommerce) that already publishes UCP or Poppy files?
- [ ] What spend cap choices should customers get for standing orders?
- [ ] Who at the venue owns the agent block list and the pause control?
- [ ] Do allergen answers given to agents need a legal disclaimer?
- [ ] Should OrderReady adopt the UCP Food vertical instead of the shopping service once it is stable?
