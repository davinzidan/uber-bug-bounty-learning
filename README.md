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

- `REPORT.md` - GitHub-ready report summary for this learning project.
- `scope-review.md` - Checklist for reading the HackerOne program scope.
- `safe-testing-plan.md` - Beginner-safe workflow after scope is confirmed.
- `target-decision-uber-rider-flow.md` - Target decision before live page observation.
- `site-observation-log.md` - Browser-only observation notes.
- `report-template.md` - Bug bounty report template.
- `screenshots/README.md` - What screenshots to capture.
- `portfolio/project-card.md` - Portfolio card draft.
- `linkedin/linkedin-post.md` - LinkedIn learning post draft.
- `assets/uber-bug-bounty-learning-cover.png` - Safe generated cover image for LinkedIn/portfolio use.

## Status

- Program guidelines review started.
- Scope asset table captured and reviewed.
- Browser-only observation completed.
- No Uber assets scanned.
- No vulnerability identified.

## Current Decision

Do not scan or actively probe Uber assets. The scope table was captured, eligible assets were identified, and one public `uber.com` rider information flow was reviewed using browser-only observation.

Eligible assets captured from the scope page include:

- `uber.com`
- `*.ubereats.com`
- `*.uberinternal.com`
- Uber's official recon data endpoints

Beginner decision:

- Avoid `*.uberinternal.com`.
- Avoid payments, fraud, promo, referral, ride, delivery, driver, merchant, wallet, and account-abuse workflows.
- Avoid scanners such as Nmap, Nikto, nuclei, ffuf, dirsearch, and automated crawling against Uber.
- No further live testing is recommended from this project.

## Findings Summary

No vulnerability was identified. The project documents scope review, safe target decision making, public page observation, and TLS/security verification.

| ID | Finding | Severity | Status |
| --- | --- | --- | --- |
| OBS-001 | Scope and rules reviewed before observation | Informational | Documented |
| OBS-002 | Public rider flow observed without form submission | Informational | Documented |
| OBS-003 | Valid HTTPS/TLS certificate observed | Informational | Documented |

Read the full report: [`REPORT.md`](REPORT.md)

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
| `screenshots/08-scope-uber-com-recon-data.png` | In-scope `uber.com` and official recon data endpoints |
| `screenshots/09-scope-ubereats-uberinternal-and-exclusions.png` | In-scope `*.ubereats.com`, `*.uberinternal.com`, and first exclusions |
| `screenshots/10-scope-exclusions-merchants.png` | Excluded assets including `merchants.ubereats.com` |
| `screenshots/11-scope-exclusions-fraud-assets.png` | Excluded brand/assets/fraud categories |
| `screenshots/12-scope-exclusions-drive-central-beta.png` | Excluded engineering, drive, beta, and scaledsolutions assets |
| `screenshots/13-scope-exclusions-transit-carshare.png` | Excluded transit, scooter, and carshare assets |

Additional observation screenshots are listed in `screenshots/README.md`. Screenshots containing account names or full URL query strings must be redacted before public posting.

## Missing Before Testing

- Lab practice evidence for the bug class before any live testing.

## Disclaimer

This project is an independent educational portfolio artifact. It is not affiliated with, endorsed by, or sponsored by Uber or HackerOne.
