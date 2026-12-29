# 1. Discovery

Two plain web requests, no login.

```
GET https://orderready.example/.well-known/poppy.json   -> 200, JSON
GET https://orderready.example/.well-known/ucp          -> 200, JSON
```

## BA checks

- Both must work for an anonymous caller (tier T0).
- A missing Poppy file means agents fall back to browsing the site as a signed-out visitor.
- Response under 500 ms at p95 (NFR-08).

## Test cases

| Case | Expected |
| --- | --- |
| Fetch each file over HTTPS | 200 and valid JSON |
| Fetch over HTTP | Redirect or refusal, never content |
| Version field | Matches the pinned version in the README |
