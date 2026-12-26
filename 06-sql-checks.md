# Prompt: data checks (SQL / MongoDB)

```
After I <action in the app>, I need to check what was saved in the database.

Write a read-only query (SELECT / find only) that shows <what to check>.

List the tables / collections and columns / fields you assumed exist,
so I can verify them. Add a short comment on what a correct result
should look like.

Schema I know about:
<paste table names or a sample document>
```

**What I check after:** real names, run it, row count makes sense. Read-only on shared environments, always.
