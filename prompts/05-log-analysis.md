# Prompt: log analysis

Logs must be cleaned of personal data before they go into a prompt.

```
Here is a log from the moment the bug happened. I did: <what I did, time>.

Tell me:
1. The first error or warning in time order (not the loudest one).
2. The most likely cause, in plain words.
3. What I can check to confirm it (a query, a request, another action).
4. How confident you are: high / medium / low, and why.

If the log isn't enough to say, tell me what else to collect.

Log:
<paste here>
```

**What I check after:** I confirm the cause another way before writing it in the bug report. A likely cause is a hypothesis until it's confirmed.
