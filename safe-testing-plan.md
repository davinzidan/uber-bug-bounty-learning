# Safe Testing Plan

Use this only after confirming the current HackerOne scope. The current beginner-safe decision is documentation and lab practice first, not live scanning.

## Phase 0 - Account and Environment

- Create a HackerOne account.
- Read Uber's full program policy.
- Use a dedicated browser profile for bug bounty testing.
- Use only your own test accounts.
- Keep all testing manual and low rate.
- Do not automate until the program scope clearly allows it.

## Phase 1 - Passive Review

Allowed learning tasks before active testing:

- Read the public program page.
- Read disclosed Uber reports, if available.
- Study app flows manually as a normal user.
- Map features without fuzzing or scanning.
- Record only non-sensitive screenshots.
- Capture the HackerOne Scope tab before deciding any target.

Screenshot ideas:

- Program scope page.
- Your testing notes/checklist.
- Lab-only practice evidence.

## Phase 1.5 - Beginner-Approved Path After Scope Capture

Use this path for the portfolio version of the project:

- Keep Uber work to scope review, policy review, and normal browser reading.
- Do not run Nmap, Nikto, nuclei, ffuf, dirsearch, Burp Intruder, automated crawlers, or vulnerability templates against Uber.
- Do not test `*.uberinternal.com` as a beginner, even though it appears eligible.
- Do not interact with rides, deliveries, wallets, referrals, promo codes, payments, driver flows, merchant flows, or fraud-related behavior.
- Do not save or expose any private account, user, driver, merchant, rider, order, or business data.
- Practice each bug class in a lab before attempting any live bug bounty test.

Recommended lab practice before live testing:

| Bug Class | Practice Lab |
| --- | --- |
| IDOR / broken access control | PortSwigger Web Security Academy, OWASP Juice Shop |
| Reflected/stored XSS | PortSwigger Web Security Academy |
| SSRF concepts | PortSwigger Web Security Academy only; do not test SSRF on Uber without a precise safe path |
| Authentication/authorization logic | OWASP Juice Shop, DVWA, Web Security Academy |
| Information disclosure with real impact | Labs only; directory listing/path disclosure alone is usually out of scope |

## Phase 2 - Low-Risk Manual Checks

Only after scope confirmation:

- Check for missing access control using your own two test accounts.
- Check whether one account can view or modify its own object only.
- Check for client-side trust issues without bypassing payment, coupons, wallet, or real order logic.
- Check for reflected input handling only where clearly safe.
- Stop if any real user data appears.

For this repository, Phase 2 is not started. It should only begin after choosing one exact eligible asset, confirming the exact test type is allowed, and proving the same bug class safely in a lab first.

## Phase 3 - Report Writing

For any valid issue, capture:

- Clear title.
- Asset and endpoint.
- Exact impact.
- Step-by-step reproduction.
- Screenshots with private data redacted.
- Suggested remediation.
- Scope confirmation screenshot.

## Do Not Do

- No Nmap/Nikto on Uber.
- No directory brute forcing.
- No nuclei templates.
- No mass subdomain enumeration against Uber-owned production infrastructure.
- No payment, coupon, wallet, or referral abuse.
- No invite or promo code enumeration.
- No account existence enumeration.
- No brute forcing, credential guessing, credential stuffing, or use of leaked passwords.
- No attempts to access driver, rider, merchant, or delivery partner data.
- No testing outside the current HackerOne scope.

## Next Safe Step

Use the captured scope screenshots to write the portfolio case study, then complete one matching lab module before any live Uber testing. A strong next lab path is:

1. PortSwigger access control labs.
2. OWASP Juice Shop broken access control challenge.
3. Write a mock HackerOne report using `report-template.md`.
4. Add lab-only screenshots to the repo.
