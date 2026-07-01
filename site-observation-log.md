# Site Observation Log - Uber Rider Flow

Date: 2026-07-01

## Target

- Asset: `uber.com`
- Page / flow: Rider public booking flow
- Account state: Logged in with researcher-owned account
- Testing mode: Browser-only observation

## Screenshots

| File | Purpose |
| --- | --- |
| `screenshots/14-uber-rider-flow-public-page.png` | Public rider page with pickup/dropoff inputs |
| `screenshots/15-uber-rider-flow-how-it-works.png` | Public informational rider flow page |
| `screenshots/16-uber-rider-flow-observation.png` | Additional browser-only observation evidence |

## Safe DevTools Checklist

Use DevTools only for observation. Do not replay, edit, fuzz, or resend requests.

### Elements Tab

- Page title observed:
- Main form fields observed:
- Buttons observed:
- Hidden fields or client-only values observed:
- Notes:

### Sources Tab

- Static JavaScript bundle names observed:
- Static CSS bundle names observed:
- Public image/static asset paths observed:
- Any comments, version strings, or build labels visible:
- Notes:

### Application Tab

Do not copy cookies, tokens, session IDs, or local storage values.

- Storage categories observed only:
- Any privacy-sensitive data visible? If yes, stop and do not save it:
- Notes:

### Security Tab

- HTTPS shown:
- Certificate valid:
- Mixed content warning:
- Notes:

## Boundaries Followed

- No scanner used.
- No request replay.
- No request modification.
- No form submission for ride booking.
- No payment, wallet, promo, referral, fraud, ride, or driver workflow testing.
- No private account data saved.

## Result

No vulnerability claim from this observation. This is a scope-confirmed, browser-only learning review.
