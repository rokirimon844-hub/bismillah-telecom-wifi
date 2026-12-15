# Bismillah Telecom WiFi

Paid WiFi access project for the Tenda AC3 router.

## Customer packages
- 1 hour — BDT 10
- 1 day — BDT 30
- 30 days — BDT 200

## Current project structure
- `index.html` — customer package selection and payment submission page.
- Google Apps Script Web App — payment intake and admin workflow (already created separately; do not replace its deployment without checking the live Apps Script project).
- Google Sheet — payment records.

## Existing payment sheet format
Keep these six columns in this exact order:
1. সময়
2. মোবাইল নম্বর
3. প্যাকেজ
4. মাধ্যম
5. Transaction ID
6. Status

Expected status values: `Pending`, `Approved`, `Rejected`.

## Important deployment checks
1. In `index.html`, verify that `SCRIPT_URL` is the exact current Google Apps Script Web App URL. Do not paste a new deployment ID unless it is copied from Apps Script > Deploy > Manage deployments.
2. Deploy the Apps Script web app with the intended access settings and verify that the customer form creates a new `Pending` row in the correct Sheet.
3. Verify the existing Admin Panel can log in, list payments, and change a test payment between `Approved` and `Rejected`.
4. Keep the admin password in Apps Script Script Properties (not in this public GitHub repository).
5. GitHub Pages serves the customer website only. It does not run a private admin backend or control the router by itself.

## Router automation status
Tenda AC3 local admin access is reachable at `http://192.168.0.1` from the shop PC. MAC Address Filter is set to Blacklist. The filter page screenshot confirms a device list, but the router's authenticated request/API behavior has not yet been tested. Therefore automatic activation and expiry are **not yet verified**.

Do not expose the Tenda admin interface or its password to the public internet. Router automation should run from the shop's local Windows PC (or another trusted local controller), and must be tested with a spare device before being used for customers.

## Payment integration status
The current customer page collects a mobile number, payment method and transaction ID. This is manual transaction verification, not a live bKash/Nagad merchant API integration. Never mark a payment as paid solely because a customer entered a Transaction ID.

## Security
- Never commit router credentials, PPPoE credentials, merchant API secrets, admin passwords, or customer personal data.
- Use a unique admin password and keep it in Apps Script Script Properties.
- Test with a dummy payment and a spare phone before accepting customers.
