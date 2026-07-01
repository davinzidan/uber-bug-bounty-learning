# Uber Bug Bounty Scope Review and Browser-Only Observation Report

Date: 2026-07-01

## Executive Summary

This project documents a beginner-safe review of Uber's public HackerOne bug bounty program scope and a browser-only observation of a public `uber.com` rider information flow.

No vulnerability was identified. No exploit attempt was performed. No scanner, fuzzing, request replay, request modification, or transaction testing was used.

The goal was to practice responsible bug bounty workflow: scope validation, rules-of-engagement review, target decision making, evidence handling, and safe reporting discipline.

## Authorization and Scope Basis

Uber's public HackerOne program scope was reviewed before any site observation. The captured scope indicated that `uber.com` is an eligible asset, while several assets and categories are ineligible or out of scope.

Important beginner decision:

- `uber.com` was selected only for browser-based observation.
- `*.uberinternal.com` was not tested.
- Excluded assets and workflows were avoided.
- Payment, wallet, promo, referral, fraud, ride booking, driver, merchant, and real user data workflows were not tested.

## Methodology

The methodology was intentionally limited:

1. Reviewed program scope and prohibited testing rules.
2. Captured in-scope and out-of-scope evidence.
3. Created a target-decision note before observing the live page.
4. Opened the public rider flow in a normal browser session.
5. Used Chrome DevTools only for passive observation:
   - Elements
   - View source
   - Security
   - Certificate viewer
   - Accessibility tree
   - DOM properties and event listener views
6. Stopped before entering pickup/dropoff data, requesting prices, payment, ride booking, or any sensitive workflow.

## Tools Used

- Chrome browser
- Chrome DevTools
- Git
- Markdown documentation

Tools intentionally not used against Uber:

- Nmap
- Nikto
- Nuclei
- ffuf / dirsearch
- sqlmap
- Burp active scan / Intruder
- Automated crawling or fuzzing

## Observations

### Scope Review

Eligible assets observed in the captured scope included:

- `uber.com`
- `*.ubereats.com`
- `*.uberinternal.com`
- official Uber recon data endpoints

Beginner decision: only `uber.com` public browser observation was performed. `*.uberinternal.com` was not tested.

### Public Rider Flow

Observed public UI elements:

- pickup location input
- dropoff location input
- `See prices` button
- public informational content about booking a trip

No pickup/dropoff values were entered. The `See prices` flow was not submitted.

### DevTools Observation

The browser-only review observed:

- normal public page HTML structure
- public metadata and page title
- script nonce and integrity attributes
- strict referrer policy meta tag
- public client-side analytics/marketing configuration
- public client-side error reporting behavior
- accessibility tree structure
- common DOM properties and event listener categories

These observations do not demonstrate security impact by themselves.

### TLS / Security Tab

Chrome DevTools showed:

- page served over valid HTTPS
- valid and trusted certificate
- certificate common name: `*.uber.com`
- certificate organization: Uber Technologies, Inc.
- issuer: DigiCert Global G2 TLS RSA SHA256 2020 CA1
- TLS 1.3 shown by Chrome
- resources served securely

This is a positive security observation, not a vulnerability.

## Findings Summary

| ID | Finding | Severity | Status |
| --- | --- | --- | --- |
| OBS-001 | Scope and rules reviewed before observation | Informational | Documented |
| OBS-002 | Public rider flow observed without form submission | Informational | Documented |
| OBS-003 | Valid HTTPS/TLS certificate observed | Informational | Documented |

No reportable vulnerability was identified.

## Evidence Handling

Screenshots were captured for learning and portfolio documentation. Screenshots containing account names, full URL query strings, session-like values, or browser state must be redacted before public posting.

Recommended public image:

- `assets/uber-bug-bounty-learning-cover.png`

Screenshots to avoid posting publicly unless redacted:

- any screenshot showing the full address bar query string
- any screenshot showing account name
- any screenshot showing DOM properties with full `baseURI`
- any screenshot showing cookies, localStorage, sessionStorage, tokens, or private account data

## Conclusion

This was a responsible learning exercise focused on safe bug bounty process, not exploitation. The activity ended after scope review, passive browser observation, and TLS/security verification.

No vulnerability should be submitted to Uber from this activity.

## Disclaimer

This project is an independent educational portfolio artifact. It is not affiliated with, endorsed by, or sponsored by Uber or HackerOne.
