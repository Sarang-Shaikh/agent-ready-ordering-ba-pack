# 5. Order agent asks the kitchen agent

A2A 1.0 names the operation `SendMessage`. The answer is a Task with a state and artifacts. Illustrative shape; see https://raw.githubusercontent.com/a2aproject/A2A/main/docs/whats-new-v1.md

```
{ "jsonrpc": "2.0", "id": "41", "method": "SendMessage",
  "params": { "message": { "role": "ROLE_USER",
    "parts": [ { "text": "Prep estimate for: 1 x family-meal-8pc, pickup today" } ] } } }

-> Task: state completed, artifact { "prep_minutes": 18, "slots": ["18:20", "18:35", "18:50"] }
```

## BA checks

A Task can come back in several states, so US-10 needs a rule for each.

| Task state | OrderReady rule |
| --- | --- |
| Completed | Offer the returned slots |
| Working (no answer in 2 seconds) | Default prep time plus 10 minutes, logged |
| Input required | Same fallback, console alert |
| Failed | Same fallback, console alert |
