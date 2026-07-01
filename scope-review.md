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

- None for scope capture. The current scope screenshots have been added.

## Step 2 - Extract Scope

| Asset | Type | In Scope? | Testing Allowed? | Notes |
| --- | --- | --- | --- | --- |
| `uber.com` | Domain | Yes, eligible | Passive review and very low-risk manual testing only | Listed as Critical. For a beginner, do not scan or automate. Confirm exact host and test type before touching anything. |
| `*.ubereats.com` | Wildcard / subdomains | Yes, eligible except excluded subdomains | Passive review and very low-risk manual testing only | Includes all subdomains except those listed out of scope. Avoid orders, payments, coupons, referrals, merchant data, and real user data. |
| `*.uberinternal.com` | Other / internal-looking wildcard | Yes, eligible | Do not test as a beginner | Although listed eligible, this is high-risk for accidental impact. Only consider with very clear program instructions and a mature test plan. |
| Recon Data endpoints | Other | Yes, eligible | Read-only manual use only | Official endpoints: `ListDomains` and `ListIPs`. Returned information does not guarantee bounty eligibility. Do not scrape aggressively or use results as permission to scan. |

Official recon endpoints noted by the program:

- `https://appsec-analysis.uber.com/public/bugbounty/ListDomains`
- `https://appsec-analysis.uber.com/public/bugbounty/ListIPs`

Both support optional `offset` and `limit` parameters. Treat them as ownership/recon references only, not as permission to actively test every returned asset.

## Explicitly Ineligible / Out of Scope Assets

| Asset / Category | Notes |
| --- | --- |
| `uber.onelogin.com` | Ineligible |
| `uber.com.cn` | Ineligible; Uber China-related assets belong to Didi Chuxing |
| `scaledsolutions*.uber.com` | Ineligible |
| `*scaledsolutions.uber.com` | Ineligible |
| `people.uber.com` | Ineligible |
| `newsroom.uber.com` | Ineligible |
| `merchants.ubereats.com` | Ineligible for same-organization role issues; cross-tenant access may still be treated differently by the program |
| `love.uber.com` | Ineligible |
| `https://brand.uber.com` | Ineligible |
| `https://assets.uber.com` | Ineligible |
| Fraud reports | Ineligible, including free rides and payment evasion |
| `et.uber.com` | Ineligible |
| `eng.uber.com` | Ineligible |
| `drive.uber.com` | Ineligible |
| `central-beta.uber.com` | Ineligible |
| `bizblog.uber.com` | Ineligible |
| `*.ubertransit.io` | Ineligible |
| `*.uberscoot.us` | Ineligible |
| `*.ubercarshare.com` | Ineligible |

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

## Beginner Decision

For this learning project, the correct current decision is:

- Do not run scanners against Uber.
- Do not test `*.uberinternal.com`.
- Do not test payments, wallet, rides, delivery, driver, merchant, coupon, referral, or fraud-related workflows.
- Use this repo first as a scope-review and responsible-research artifact.
- Practice likely bug classes in labs before attempting a live report.

If live testing is attempted later, start only with normal browser use on a clearly eligible public asset, using only accounts owned by the researcher, and stop immediately if sensitive data or unexpected impact appears.
