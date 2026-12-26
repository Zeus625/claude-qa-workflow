# claude-qa-workflow

How I use Claude as a QA assistant — and where I deliberately don't.

I'm Volodymyr Tereshchuk, a Senior QA Engineer with 8+ years in healthcare, fintech and banking. Twice I was the only QA on a project, so I had to find ways to cover more without cutting corners. This repository is the workflow I built for that: AI does the repetitive work fast, I keep control of the decisions and the verification.

This is not a prompt collection copied from the internet. The rules here come from my own experience on different projects: mistakes I've seen AI make, what the business actually needs from QA, and what makes a product better for the people who use it.

## What's inside

```
claude-qa-workflow/
├── CLAUDE.md                  # Instructions Claude follows when working in a QA project
├── docs/
│   ├── workflow.md            # The full process, step by step, with a diagram
│   └── verification-rules.md  # How I check AI output before trusting it
├── prompts/                   # Reusable prompts for each QA task
│   ├── 01-requirements-review.md
│   ├── 02-test-cases.md
│   ├── 03-test-data.md
│   ├── 04-bug-report.md
│   ├── 05-log-analysis.md
│   ├── 06-sql-checks.md
│   ├── 07-regression-scope.md
│   └── 08-playwright-from-test-case.md
├── templates/                 # Formats the output must follow
│   ├── test-case.md
│   ├── bug-report.md
│   └── test-summary.md
└── examples/
    └── openemr-appointments/  # The workflow applied to a real open-source EHR
```

## The workflow in one picture

```mermaid
flowchart LR
    A[Requirement / user story] --> B[AI: requirements review<br/>questions and risks]
    B --> C{Me: clarify with<br/>PO / developers}
    C --> D[AI: draft test cases<br/>and test data]
    D --> E{Me: review, cut,<br/>add edge cases}
    E --> F[Manual execution<br/>on the real system]
    F --> G[AI: draft bug report<br/>from my notes and logs]
    G --> H{Me: reproduce again,<br/>verify every step}
    H --> I[Jira]
    F --> J[AI: Playwright draft<br/>for stable cases]
    J --> K{Me: run, fix,<br/>review the code}
```

Diamonds are the points where a human decides. AI never moves a ticket, never marks a test as passed, and never sends anything on its own.

## Principles

1. **AI drafts, I decide.** Test cases, bug reports and test data start as AI drafts. Nothing reaches Jira until I've checked it against the real system.
2. **No pass without evidence.** A test passes because I ran it and saw the result, not because the AI said the logic looks right.
3. **No real patient or customer data in prompts.** In healthcare and fintech this is non-negotiable. Test data is synthetic; logs are cleaned before analysis.
4. **When AI repeats a mistake, the rule goes into CLAUDE.md.** The instructions file grows from real failures, not theory.
5. **Some testing stays human.** Exploratory testing, accessibility with a screen reader, SSO and captcha flows, real mobile devices, and judging whether something *feels* usable. See [verification-rules.md](docs/verification-rules.md).

## Where AI saves me the most time

| Task | Without AI | With this workflow |
|---|---|---|
| Synthetic test data for a form or API | manual, slow | a few minutes, then I check it |
| First draft of test cases from a user story | from scratch | a draft I review and extend |
| Bug report from my rough notes | rewrite each time | structured draft, I verify steps |
| Reading a long log to find the cause | line by line | AI points to suspects, I confirm |
| SQL to check data after a test | write and debug | draft query, I run and validate |
| Finding related user stories and affected functionality | search Jira and docs by hand | AI finds candidates much faster, I check they're relevant and drop the rest |
| Test strategy for a new feature | from scratch | AI proposes a first version, I adjust it: add what's missing, remove what doesn't fit |

## Example

[examples/openemr-appointments](examples/openemr-appointments) shows the whole cycle on [OpenEMR](https://www.open-emr.org/), an open-source medical records system: the requirement, what the AI produced, and what I changed after checking it on the public demo.

One of the issues I found during this review is reported to the OpenEMR project: [openemr/openemr#16940](https://github.com/openemr/openemr/issues/16940).

## Related repositories

- [OpenEMR-Testing](https://github.com/Zeus625/OpenEMR-Testing) — manual testing artifacts for OpenEMR
- [QAOpsPlaywright](https://github.com/Zeus625/QAOpsPlaywright) — my test framework with TypeScript and Playwright

## About me

- Senior QA Engineer, 8+ years: healthcare (patient intake and notifications), fintech (e-signature), banking
- Sole QA on two projects: owned the test strategy, regression and release sign-off
- Web, API (Postman), native iOS, Android and Windows apps, accessibility with NVDA
- SQL and NoSQL (MongoDB), log analysis to find the root cause, not just the symptom
- Automation: TypeScript + Playwright framework of my own, C# + Selenium regression support
- Based in Ukraine, B2B contractor, can travel for business trips

Open to remote QA contracts. Reach me on [LinkedIn](https://www.linkedin.com/in/volodymyr-tereshchuk-7aa971171/).
