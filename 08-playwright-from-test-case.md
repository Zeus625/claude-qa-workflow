# Prompt: Playwright test from a manual test case

Only for cases that are already verified manually and stable.

```
Write a Playwright test in TypeScript for the test case below.

Rules:
- Locators: getByRole, getByLabel, getByText first. No generated CSS classes.
- No waitForTimeout. Use web-first assertions (expect(...).toBeVisible()).
- One test = one test case. Name the test with the test case ID.
- Test data from a separate fixture, not hard-coded in the test.
- If you don't know a label or role, write a TODO comment, don't guess.

Test case:
<paste here>
```

**What I check after:** it runs; it fails when I break the condition on purpose; locators are stable; I review the code before merge.
