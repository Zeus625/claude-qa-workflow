# The workflow, step by step

This is how a feature goes from user story to release when I work with Claude. Each step says what the AI does, what I do, and why the split is there.

## 1. Requirements review

**AI:** reads the user story and lists unclear points, missing acceptance criteria, risks and questions for the PO. Prompt: [01-requirements-review.md](../prompts/01-requirements-review.md).

**Me:** I decide which questions are real and take them to the PO or developers. AI often asks about things that are obvious from the product context, and it can't know about decisions made in calls.

**Why:** finding a gap in the requirement is the cheapest bug fix there is.

## 2. Test design

**AI:** drafts test cases and synthetic test data. Prompts: [02-test-cases.md](../prompts/02-test-cases.md), [03-test-data.md](../prompts/03-test-data.md).

**Me:** I remove duplicates, merge nothing that should stay separate, and add the cases that come from knowing the product and its history — the places where it broke before.

**Why:** AI is good at systematic coverage (boundaries, empty fields). It doesn't know where this particular system is fragile.

## 3. Execution

**AI:** nothing. I test on the real system.

**Me:** run the cases, do exploratory testing around them, check accessibility and real devices where it matters.

**Why:** a test is only a test when someone actually runs it.

## 4. Bug reporting

**AI:** turns my rough notes, screenshots and log fragments into a structured bug report. Prompts: [04-bug-report.md](../prompts/04-bug-report.md), [05-log-analysis.md](../prompts/05-log-analysis.md).

**Me:** reproduce the bug once more following exactly the steps AI wrote. If the steps don't reproduce it, the report doesn't go out. I set severity.

**Why:** a bug report a developer can't reproduce wastes more time than no report.

## 5. Data checks

**AI:** drafts SQL or MongoDB queries to confirm what the system saved. Prompt: [06-sql-checks.md](../prompts/06-sql-checks.md).

**Me:** run the query, check it actually returns what it claims, adjust table and column names.

## 6. Regression and release

**AI:** given the list of changes in a release, suggests which areas to retest and why. Prompt: [07-regression-scope.md](../prompts/07-regression-scope.md).

**Me:** decide the final scope based on risk and time, run it, write the summary.

## 7. Automation

**AI:** turns a stable, manually verified test case into a Playwright draft. Prompt: [08-playwright-from-test-case.md](../prompts/08-playwright-from-test-case.md).

**Me:** run it, fix locators, make sure it fails when it should (I break the condition on purpose once), review the code before it's merged.

**Why:** a test that never fails proves nothing.
