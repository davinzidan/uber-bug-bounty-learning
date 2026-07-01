# Target Decision - Uber Rider Public Flow

Date: 2026-07-01

## Observed Target

- Asset: `uber.com`
- Flow observed: Rider booking / start riding page
- Example URL observed: `https://www.uber.com/in/en/start-riding/`
- Account state: Logged in with researcher-owned account

## Scope Decision

`uber.com` is listed as eligible in the captured HackerOne scope screenshots. This does not mean every action is safe or reportable. Testing must still follow the program rules, exclusions, and low-impact boundaries.

## Allowed For This Learning Session

- Capture screenshots of public UI pages.
- Map normal browser flow at a human pace.
- Record visible page names, URLs, buttons, and navigation paths.
- Use only researcher-owned account data.
- Stop before payment, ride booking, promo/referral, wallet, fraud, or real transaction actions.
- Do not save private account details, session tokens, cookies, precise live location, phone numbers, or payment details.

## Not Allowed For This Learning Session

- No Nmap, Nikto, nuclei, ffuf, dirsearch, sqlmap, or automated scanners.
- No Burp active scan, Intruder, fuzzing, or high-volume requests.
- No payment method testing.
- No ride booking or cancellation abuse.
- No promo code, referral, coupon, wallet, fare, or fraud testing.
- No attempts to access rider, driver, merchant, delivery, or other user data.
- No testing of `*.uberinternal.com`.

## Current Safe Test Objective

Perform only a manual page-flow review:

1. Confirm the target is `uber.com`.
2. Screenshot the public rider page without private data.
3. Note visible user-controlled inputs.
4. Stop before submitting any booking, payment, or ride request.
5. Convert observations into learning notes, not vulnerability claims.

## Evidence To Capture

- Screenshot of the rider flow page showing the URL and UI.
- Screenshot of this target-decision file.
- Screenshot of the HackerOne scope entry for `uber.com`.

## Current Status

No vulnerability testing performed. No scanners used. No Uber assets probed beyond normal browser page viewing.
