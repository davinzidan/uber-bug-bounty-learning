# Bug Bounty Report Template

## Title

Short, specific vulnerability title.

Example:

`IDOR allows user A to view user B's test object in <in-scope asset>`

## Program and Scope

- Program: Uber on HackerOne
- Asset tested:
- Scope screenshot: `screenshots/03-in-scope-assets.png`
- Date tested:

## Summary

Explain the vulnerability in two or three sentences.

## Impact

Explain what an attacker could do and why it matters.

Avoid exaggeration. Be precise.

## Steps to Reproduce

1. Log in as test account A.
2. Perform the normal action.
3. Capture request/response.
4. Log in as test account B.
5. Repeat the controlled test.
6. Show the authorization failure.

## Evidence

Add screenshots or redacted request/response snippets.

## Remediation

Explain the fix in practical terms.

## Safety Notes

- Used only owned test accounts.
- Did not access real user data.
- Did not perform automated scanning.
- Stopped testing after confirming impact.
