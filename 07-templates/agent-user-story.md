# US-XX [Title]

| Field | Value |
| --- | --- |
| Epic | |
| Protocol and version | |
| Minimum tier | T0 / T1 / T2 / T3 / T4 |
| Scope | |
| Approval | None / per action / standing mandate |
| Reversible | Yes / No |
| Evidence | What record proves the customer agreed |

## Story

As a [customer] using [a personal agent], I want the agent to [action] so that [outcome].

## Acceptance criteria

1. Given [tier or scope], when [agent action], then [system response and log].
2. Given [missing scope], when [agent action], then [rejection naming the missing scope].
3. Given [approval needed], then [action completes only after customer approval on our own page].
4. Given [revocation], then [next call fails within N seconds].

## Checklist before sign-off

- [ ] Names the three parties: customer, agent, system
- [ ] States what happens when the scope is missing
- [ ] States what happens when the cart or request changes after approval
- [ ] States the audit record
- [ ] States the fallback if an internal agent does not answer
