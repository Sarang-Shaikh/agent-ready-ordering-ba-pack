# How to adapt this pack to your product

Answer these eight questions before copying anything. Each answer changes a specific file.

| # | Question | File it changes |
| --- | --- | --- |
| 1 | Is your product on a platform (Shopify, Square, BigCommerce) that already publishes discovery files? | `04-discovery-files/`, release plan |
| 2 | Which agent surfaces matter to your customers: Gemini and AI Mode, ChatGPT, Muse, others? | Protocol map (UCP, ACP or both) |
| 3 | Which actions are irreversible or move money? | Capability matrix, scope hints |
| 4 | What must a customer approve every time, and what can run under a standing limit? | Tiers, AP2 mandates, US-05 equivalent |
| 5 | What personal data may an agent see at each scope? | Scope catalogue, NFR-05 |
| 6 | Does your payment provider support agent payments and mandates? | Release plan, risks |
| 7 | Who in the business can block an agent or pause agent traffic? | NFR-04, NFR-13, staff console story |
| 8 | Which regulations apply (privacy, payments, sector rules)? | NFR-14, disclaimers |

## Steps

1. Copy `07-templates/` into your project.
2. List every action your product offers. Put each in the capability matrix with a tier.
3. Group irreversible actions into scopes. Keep the count small; 5 was enough here.
4. Write one story per action group using the story template.
5. Write the error table before the happy path is built.
6. Do labs 1 to 3 against your own domain or a competitor's.
7. Pin protocol versions in your README and add a last verified date.

## What not to copy

- The targets. They are proposals for a demo.
- The sample JSON. Validate against the current spec.
- The reason codes. Map them to what your chosen protocol version defines.
