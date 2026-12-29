# Non-functional requirements

Fourteen requirements. Security and audit carry the most weight because the caller is software acting for a person.

| ID | Area | Requirement |
| --- | --- | --- |
| NFR-01 | Security | Tokens are short-lived and bound to the agent's key; a replayed token from another client is rejected |
| NFR-02 | Security | Customer passwords and card numbers are never visible to any agent |
| NFR-03 | Security | Menu text, order notes and tool results are treated as data; instructions inside them are never executed |
| NFR-04 | Security | Allow and block lists by agent client ID, changeable without a deploy |
| NFR-05 | Privacy | Agents receive the minimum fields per scope; no phone, email or full payment detail under `poppy:read` |
| NFR-06 | Audit | Every agent action is logged with timestamp, agent ID, customer ID, scope, action and outcome; retained 24 months |
| NFR-07 | Audit | Every paid order stores its AP2 mandate reference for dispute handling |
| NFR-08 | Performance | Discovery files under 500 ms p95; menu search under 1 s p95; checkout preparation under 3 s p95 |
| NFR-09 | Availability | Agent endpoints 99.5% monthly during opening hours |
| NFR-10 | Rate limits | 60 requests per minute per agent session; 5 checkouts per customer per hour |
| NFR-11 | Consistency | Price, stock and opening hours shown to agents match the website within 30 seconds |
| NFR-12 | Versioning | Each protocol version is pinned; one previous UCP version stays supported for 90 days after an upgrade |
| NFR-13 | Control | Staff can pause all agent ordering in one action; agents get a clear "temporarily unavailable" response |
| NFR-14 | Compliance | Australian Privacy Principles for personal data; card handling stays with a PCI DSS compliant payment provider |
