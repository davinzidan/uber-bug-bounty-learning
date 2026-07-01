# Uber HackerOne Scope Review

Program page: https://hackerone.com/uber

## Step 1 - Capture Program Basics

Captured screenshots:

- `screenshots/01-program-overview.png`
- `screenshots/02-program-terms-ground-rules.png`
- `screenshots/03-prohibited-testing.png`
- `screenshots/04-eligibility-and-out-of-scope.png`
- `screenshots/05-out-of-scope-examples.png`
- `screenshots/06-account-financial-fraud.png`
- `screenshots/07-report-quality.png`

Still needed:

- `screenshots/08-in-scope-assets.png` - Click the `Scope` tab on HackerOne and capture the in-scope asset table.
- `screenshots/09-out-of-scope-assets.png` - Capture the out-of-scope asset table, if shown separately.

## Step 2 - Extract Scope

Fill this table after reading the current HackerOne page.

| Asset | Type | In Scope? | Testing Allowed? | Notes |
| --- | --- | --- | --- | --- |
| TBD | Web | No decision yet | No | Need exact asset from HackerOne Scope tab |
| TBD | API | No decision yet | No | Need exact asset from HackerOne Scope tab |
| TBD | Mobile | No decision yet | No | Need exact asset from HackerOne Scope tab |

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
| Using or interacting with accounts you do not own | Do not perform |
| Changing passwords on accounts you did not create | Stop and report immediately if encountered |
| Public disclosure without Uber review and consent | Do not perform |
| Invite/promo code enumeration | Out of scope |
| Account existence enumeration | Out of scope |
| Automated scanner-only reports | Out of scope without manual impact validation |
| Stack traces, path disclosure, directory listings | Out of scope by themselves |
| Open ports or banners without proof of impact | Out of scope |
| Rate limit / DoS reports | Out of scope |

## Current Notes From Program Text

- Testing must use only accounts that are your own personal/test accounts.
- Reports should clearly reference your `@wearehackerone.com` email address by default.
- Stop testing if you are unsure whether your test case may cause destructive data or system damage.
- If user information is encountered, stop at adequate proof of concept, report immediately, and do not save/copy/store/transfer/disclose the information.
- Valid reports must show a reproducible security impact.
- Uber evaluates impact based on user/company asset security impact, not just vulnerability class or domain.
- Video PoCs are considered only with a completed report; standalone videos are closed.
- Public disclosure requires explicit review and consent through HackerOne.

## Step 4 - Decision

Before testing, answer:

- Is the exact asset listed as in scope?
- Is the test type allowed?
- Can the test be done using accounts/data you own?
- Can you stop immediately if unexpected sensitive data appears?
- Is the expected impact low and controlled?

If any answer is no, do not test.
