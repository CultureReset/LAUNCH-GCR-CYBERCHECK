# LAUNCH-GCR-CYBERCHECK

The April 2026 launch page for Gulf Coast Radar and CyberCheck: one landing page with a contact form, plus the privacy policy, terms of service and SMS terms.

Static HTML on Vercel with one serverless function. Nothing current depends on it.

## How it works

- `index.html` is the landing page.
- `api/contact.js` saves each sales lead to Supabase, then asks the CyberCheck API to send the lead notification by SMS and email. The service key comes from an environment variable.
- `privacy.html`, `terms.html` and `sms-terms.html` are the legal pages required for SMS messaging.

## Secrets and environment

`api/contact.js` and `index.html` now use a Supabase publishable key instead of the legacy anon JWT; the serverless function reads `SUPABASE_PUBLISHABLE_KEY` and falls back to a built-in publishable key, which is meant to be public (Nov 17). Removing a value from the latest commit does not remove it from git history, so any key that was committed earlier should be treated as exposed until it is rotated.
