# Prompt: regression scope

```
These changes go into the next release:
<list of tickets / short descriptions>

These are the main areas of the product:
<list of modules>

For each change, tell me which areas could be affected and why
(shared components, shared data, same API). Then give me a regression
list ordered by risk: must test / should test / can skip if no time.
```

**What I check after:** I adjust by what I know broke in previous releases and by the time we actually have. I own the final scope.
