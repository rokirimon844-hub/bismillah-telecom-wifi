# Bismillah Telecom — setup verification report

Last checked: 2026-12-15

## Confirmed from the connected GitHub repository
- Default branch contains `index.html` and `README.md`.
- Customer packages are 1 hour / BDT 10, 1 day / BDT 30, and 30 days / BDT 200.
- Customer page collects phone number, payment method, and transaction ID.
- The page submits to a Google Apps Script Web App URL using a `no-cors` request.
- Because `no-cors` hides the response from the browser, the page cannot prove that Google Apps Script stored the payment. The success text is not proof of payment or even proof of row creation.
- No backend source code, Google Sheet schema, admin endpoint, or credentials are stored in this repository.

## Tests possible from the current evidence
| Area | Result | Reason |
|---|---|---|
| GitHub repository access | PASS | Connected GitHub tool read the repository |
| Customer page source review | PASS | Read current `index.html` |
| Package price review | PASS | All three configured prices match the requested prices |
| Google Apps Script write/read test | NOT VERIFIED | Endpoint could not be inspected; no test sheet access |
| Admin approve/reject | NOT VERIFIED | Admin backend source and endpoint not in repository |
| Live bKash payment | NOT VERIFIED | No merchant onboarding or live API credentials; transaction-ID text alone is not payment verification |
| Live Nagad payment | NOT VERIFIED | No merchant onboarding or live API credentials |
| Tenda AC3 MAC-filter automation | NOT VERIFIED | Screenshot confirms blacklist UI/list only; authenticated API request and firmware behavior not tested |
| Automatic expiry enforcement | NOT VERIFIED | Requires a reliable local router controller and persistent scheduler/database |

## Required before production
1. Inspect the existing Google Apps Script source and its linked Sheet. Preserve the current deployment until the code is understood.
2. Submit one clearly labelled test transaction and verify the exact row appears in the correct Sheet. Do not use a real payment for this test.
3. Test admin login, Pending list, Approve, Reject, duplicate transaction handling, and audit log.
4. For live bKash, obtain the merchant-approved Checkout/Tokenized Checkout credentials and implement server-side create/execute/query verification. Never trust a browser redirect or a customer-entered transaction ID alone.
5. For live Nagad, obtain the official merchant API credentials and current integration guide from the merchant onboarding channel, then implement server-side verification.
6. Test the Tenda AC3 MAC-filter request on a spare device. Record the exact firmware version, request method, required session/CSRF values, and resulting device state. Do not expose router admin credentials or its web interface publicly.
7. Implement the controller as an outbound-only, authenticated local agent on the shop PC. It must fail closed: if payment verification is unavailable, do not activate access. It should keep an auditable expiry queue and retry safely.
8. Test expiry and recovery with a spare device before serving paying customers.

## Do not publish secrets
Never commit bKash/Nagad API secrets, Google service credentials, Apps Script admin passwords, router credentials, PPPoE credentials, or customer transaction records to GitHub.
