# Prompt: synthetic test data

```
Generate synthetic test data for the form / API below as a table (or JSON
if I ask for it).

Include valid rows and invalid rows. For each invalid row, say which rule
it breaks. Include boundary values for every field with a limit.

All data must be clearly fake:
- emails on example.com
- phone numbers in the 555 range
- names that are obviously test names
- no real medical, financial or ID numbers; use the test card numbers
  published by payment providers if cards are needed

Fields and rules:
<paste here>
```

**What I check after:** that "valid" rows really are valid by the current rules, and that the data loads without errors.
