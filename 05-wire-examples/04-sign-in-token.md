# 4. Sign-in token

After the customer signs in on OrderReady's page, the agent swaps a signed assertion for a token bound to its own key. Illustrative shape; exact fields are in the Poppy 1.0 spec (https://personalagentprotocol.org/docs/1.0/spec).

```
POST /poppy/token HTTP/1.1
DPoP: <proof signed with the agent's key>
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer
&assertion=<signed statement: which agent, which user>
&scope=poppy:read orderready.checkout:manage
```

## BA checks

- The token works only with a matching proof on every later call. This makes NFR-01 testable.
- The agent gets only the scopes it asked for and the customer granted.
- A revocation endpoint must exist (US-09).

## Test cases

| Case | Expected |
| --- | --- |
| Valid token, valid proof | Call succeeds |
| Valid token, proof from another key | Rejected |
| Token after revocation | Rejected within 60 seconds |
| Request for a scope the customer declined | Token issued without it |
