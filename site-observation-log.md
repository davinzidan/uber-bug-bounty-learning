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
| `screenshots/17-devtools-elements-rider-flow.png` | DevTools Elements tab on rider flow page |
| `screenshots/18-devtools-elements-how-it-works.png` | DevTools Elements tab on public informational section |
| `screenshots/19-view-source-public-page.png` | Browser view-source observation of public page HTML |
| `screenshots/20-devtools-security-tab.png` | DevTools Security tab showing valid HTTPS |
| `screenshots/21-certificate-viewer-uber-com.png` | Certificate viewer showing public certificate details |
| `screenshots/22-devtools-accessibility-tree.png` | DevTools Accessibility tree observation |
| `screenshots/23-devtools-properties-view.png` | DevTools Properties observation, needs redaction before public use |
| `screenshots/24-devtools-event-listeners-view.png` | DevTools Event Listeners observation |

Public upload note: screenshots showing full address-bar query parameters, account name, cookies, tokens, storage values, or session-like identifiers must be redacted before GitHub, LinkedIn, or portfolio use.

## Safe DevTools Checklist

Use DevTools only for observation. Do not replay, edit, fuzz, or resend requests.

### Elements Tab

- Page title observed: `Explore the Uber Platform | Earn & Ride | Uber`
- Main form fields observed: pickup location, dropoff location
- Buttons observed: `See prices`
- Visible structural markers observed: `main`, `Navigation`, `Notification`, `CROMapHero`, `ContentConnected`
- Hidden fields or client-only values observed: none recorded
- Notes: Elements were inspected only. No HTML was edited and no form was submitted.

### Sources Tab

- Static JavaScript bundle names observed: `client-vendor-...js`
- Static CSS bundle names observed: page CSS classes loaded from the public page
- Public image/static asset paths observed:
- Any comments, version strings, or build labels visible: public source contained a server-side render build hash and script integrity attributes
- Notes: Source was viewed only. The raw source should not be published because it may contain transient nonce/build/query values.

### Application Tab

Do not copy cookies, tokens, session IDs, or local storage values.

- Storage categories observed only:
- Any privacy-sensitive data visible? If yes, stop and do not save it:
- Notes:

### Accessibility / Properties / Event Listeners

- Accessibility tree observed: yes
- Accessible labels observed: pickup/dropoff fields and `See prices` link/button text were visible in DevTools
- Properties observed: DOM properties only; screenshot contains full page `baseURI` and must be redacted before public upload
- Event listeners observed: common browser/framework event listener categories visible
- Notes: No properties were modified, no listeners were triggered manually, and no requests were replayed.

### Security Tab

- HTTPS shown: yes
- Certificate valid: yes
- Mixed content warning: none observed in DevTools Security overview
- Certificate common name observed: `*.uber.com`
- Certificate organization observed: Uber Technologies, Inc.
- Issuer observed: DigiCert Global G2 TLS RSA SHA256 2020 CA1
- TLS details observed: TLS 1.3 with secure connection settings shown by Chrome
- Resource loading observed: all resources served securely
- Notes: Certificate viewer was opened for public certificate details only.

## Boundaries Followed

- No scanner used.
- No request replay.
- No request modification.
- No form submission for ride booking.
- No payment, wallet, promo, referral, fraud, ride, or driver workflow testing.
- No private account data saved.

## Result

No vulnerability claim from this observation. This is a scope-confirmed, browser-only learning review.

## Current Public-Source Notes

The public page source showed:

- Standard HTML document metadata.
- A public page title.
- Script nonce and integrity attributes.
- A strict referrer policy meta tag.
- Public analytics/marketing configuration.
- Public client-side error reporting behavior to `/_errors`.
- Public preload/cache calls for site behavior.

These are observations only. No impact has been proven and no vulnerability should be claimed from this alone.

## Current Security-Tab Notes

The Chrome Security tab showed the page as secure with a valid, trusted certificate and resources served securely. This is a positive control observation, not a vulnerability.

## Current Accessibility / DOM Notes

The DevTools accessibility and DOM panels showed normal page structure for a public rider information flow. This is useful for learning how modern web applications expose UI structure, but it does not demonstrate security impact.
