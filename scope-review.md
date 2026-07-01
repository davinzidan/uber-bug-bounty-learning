# Uber HackerOne Scope Review

Program page: https://hackerone.com/uber

## Step 1 - Capture Program Basics

Take screenshots of:

1. Program name and policy header.
2. Safe harbor / legal terms section.
3. In-scope assets table.
4. Out-of-scope assets table.
5. Prohibited testing / rules of engagement.
6. Rewards / severity table, if visible.
7. Disclosure rules.

Save screenshots in `screenshots/` with these names:

- `01-program-overview.png`
- `02-safe-harbor.png`
- `03-in-scope-assets.png`
- `04-out-of-scope-assets.png`
- `05-prohibited-testing.png`
- `06-rewards-severity.png`
- `07-disclosure-rules.png`

## Step 2 - Extract Scope

Fill this table after reading the current HackerOne page.

| Asset | Type | In Scope? | Testing Allowed? | Notes |
| --- | --- | --- | --- | --- |
| TBD | Web | TBD | TBD | Paste exact scope text before testing |
| TBD | API | TBD | TBD | Paste exact scope text before testing |
| TBD | Mobile | TBD | TBD | Paste exact scope text before testing |

## Step 3 - Red Lines

Write down anything explicitly forbidden.

| Prohibited Activity | Notes |
| --- | --- |
| DoS / stress testing | Do not perform |
| Brute force / credential attacks | Do not perform |
| Social engineering | Do not perform |
| Physical attacks | Do not perform |
| Testing third-party systems | Do not perform unless explicitly in scope |
| Accessing other users' data | Do not perform |

## Step 4 - Decision

Before testing, answer:

- Is the exact asset listed as in scope?
- Is the test type allowed?
- Can the test be done using accounts/data you own?
- Can you stop immediately if unexpected sensitive data appears?
- Is the expected impact low and controlled?

If any answer is no, do not test.
