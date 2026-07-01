# Uber Bug Bounty Learning Journal

This repository is a safe learning journal for studying Uber's public bug bounty workflow and practicing professional vulnerability research habits.

## Important Scope Rule

Do not test any Uber asset until the current HackerOne program scope is reviewed and the asset/test type is confirmed as allowed.

Program page:

- https://hackerone.com/uber

## Learning Goal

- Learn how to read a real bug bounty scope.
- Build a safe target-selection checklist.
- Practice passive reconnaissance and report writing.
- Avoid noisy, destructive, or out-of-scope testing.
- Prepare a professional portfolio artifact without exposing private data or unauthorized test results.

## What Is Allowed Before Scope Review

- Read the HackerOne policy.
- Take notes on in-scope and out-of-scope assets.
- Review public writeups and disclosed reports.
- Prepare a testing plan.
- Practice on labs such as OWASP Juice Shop, Web Security Academy, or intentionally vulnerable API labs.

## What Is Not Allowed Until Confirmed In Scope

- Nmap, Nikto, dirsearch, ffuf, nuclei, or mass scanning against Uber domains.
- Burp testing against Uber APIs.
- Account takeover attempts.
- Coupon, wallet, payment, referral, or promotion abuse.
- Testing real rider, driver, merchant, delivery, or payment data.
- Testing assets not listed in the current HackerOne scope.
- Denial of service, brute force, credential stuffing, spam, or rate-limit testing.

## Repository Contents

- `scope-review.md` - Checklist for reading the HackerOne program scope.
- `safe-testing-plan.md` - Beginner-safe workflow after scope is confirmed.
- `report-template.md` - Bug bounty report template.
- `screenshots/README.md` - What screenshots to capture.
- `portfolio/project-card.md` - Portfolio card draft.
- `linkedin/linkedin-post.md` - LinkedIn learning post draft.

## Status

- Program guidelines review started.
- Scope asset table still pending.
- No testing performed.
- No Uber assets scanned.

## Current Decision

Do not test yet. The program guidelines and exclusions were reviewed, but the actual HackerOne `Scope` tab / asset table has not been captured. Testing can start only after a specific asset is confirmed in scope and the test type is allowed.

## Screenshots Captured

| Screenshot | Purpose |
| --- | --- |
| `screenshots/01-program-overview.png` | Program highlights and rewards |
| `screenshots/02-program-terms-ground-rules.png` | Overview and ground rules |
| `screenshots/03-prohibited-testing.png` | Do-not-test rules |
| `screenshots/04-eligibility-and-out-of-scope.png` | Eligibility and out-of-scope section start |
| `screenshots/05-out-of-scope-examples.png` | Out-of-scope examples |
| `screenshots/06-account-financial-fraud.png` | Fraud scope notes |
| `screenshots/07-report-quality.png` | Report quality expectations |

## Missing Before Testing

- Screenshot of the HackerOne `Scope` tab showing in-scope assets.
- Screenshot of the HackerOne `Scope` tab showing out-of-scope assets, if separate.
- A written target decision: exact asset, account type, and test type.
