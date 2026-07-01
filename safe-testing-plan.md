# Safe Testing Plan

Use this only after confirming the current HackerOne scope.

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

## Phase 2 - Low-Risk Manual Checks

Only after scope confirmation:

- Check for missing access control using your own two test accounts.
- Check whether one account can view or modify its own object only.
- Check for client-side trust issues without bypassing payment, coupons, wallet, or real order logic.
- Check for reflected input handling only where clearly safe.
- Stop if any real user data appears.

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

Click the `Scope` tab on the Uber HackerOne page and screenshot the asset table. Until that exact scope is visible, the only approved activity is reading and note-taking.
