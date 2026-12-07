# LAUNCH-GCR-CYBERCHECK

**What it is:** the April 2026 sales launch page for Gulf Coast Radar and CyberCheck: one static landing page with a lead form, plus the privacy policy, terms of service and SMS terms.
**What it does:**
- It pitches "the all-in-one booking and business platform for Gulf Coast businesses".
- It collects leads (business, name, phone, email, business type, interests, SMS consent) through `/api/contact`.
- That endpoint stores each lead in Supabase and asks the CyberCheck API to send the SMS and email notifications.
- It logs page views and CTA clicks to Supabase.

**Status:** a finished static site, built on 2026-04-19. The only code change since then is a key swap on 2026-11-17. Nothing current depends on it.

## Where it fits

This is a marketing page for two A NEXT GENT owner surfaces:
- **Gulf Coast Radar (GCR):** the public visitor guide.
- **CyberCheck:** the private business network and dashboard.

It writes leads into the shared Supabase project and hands notification sending to the separate CyberCheck API (`cybercheck-api-database` on Vercel), which holds the Twilio and Brevo settings. It is not part of the box or approval stack.

## How it works

1. `index.html` is a single page with inline CSS and JS. It has a sticky nav with both logos, a hamburger menu on mobile, and these sections: the problem, the platform, how it works / how everything connects, why GCR wins, business types and a "get started" call to action. There is also a modal form and an inline form.
2. On submit, `modalSubmit()` or `inlineSubmit()` collects the fields and the interests checkboxes (Full Business Page, Booking Platform, Structured Data, Automations, QR Menu), requires SMS consent, and `POST`s JSON to `/api/contact`.
3. `api/contact.js` (a Vercel serverless function):
   - normalises the fields and rejects a lead with no phone and no email (400)
   - inserts the row into the Supabase table `sales_leads` with the publishable key
   - fires a request at `${CYBERCHECK_API_URL}/api/gcr/lead-notify` without waiting for it
   - returns `{ok:true}`, even on most errors
4. `trackEvent()` in `index.html` posts `page_view` and `cta_click` events straight to the Supabase REST table `page_events`, using the publishable key.

## What's inside

| File | What it is |
| --- | --- |
| `index.html` | The landing page: about 65 KB of HTML, CSS and JS, including forms and analytics. |
| `api/contact.js` | The lead capture endpoint. |
| `privacy.html`, `terms.html`, `sms-terms.html` | Legal pages for SMS messaging and the forms. |
| `gcr-logo.jpg`, `cybercheck-logo.jpg` | The two logos. |
| `package.json` | One dependency: `@supabase/supabase-js`. |
| `vercel.json` | Function settings for `api/contact.js` (128 MB, 10 s). |
| `README.md` | This file. |

## Run / deploy

Deployed as a static Vercel project, with the `api/` folder served as serverless functions. Locally: `npm install` then `vercel dev`.

- **Env vars (optional; there are hard-coded fallbacks):** `SUPABASE_PUBLISHABLE_KEY`, `CYBERCHECK_API_URL`.
- **Supabase tables used:** `sales_leads` (insert) and `page_events` (insert).

## Last month

- 2026-11-11: a README was added.
- 2026-11-17: "Replace hardcoded legacy anon key with a publishable key". `index.html` and `api/contact.js` now use the Supabase publishable key, and the insert no longer asks for the row back.
- Other remote branches: `replace-legacy-anon-with-publishable`, `docs/product-readme`, `docs/repository-readme-overview` and `claude/repo-code-analysis-y4n1k7`.

## Gaps and risks

- **Hard-coded values.** The Supabase project URL and a publishable key are hard-coded in `index.html` and as fallbacks in `api/contact.js`. Publishable keys are meant for browsers, so the protection depends on Supabase RLS allowing only inserts on `sales_leads` and `page_events`. That was not verified here.
- **Old key in git history.** The legacy anon JWT that the 2026-11-17 commit replaced is still in the history of `index.html` (commits before `d9637a2`). Rotate or disable that key if it hasn't been done already.
- **Lost leads are invisible.** `api/contact.js` returns `ok:true` even when the Supabase insert fails, and it doesn't wait for the notify call. The forms show success regardless.
- **Open CORS.** `/api/contact` allows any origin (`Access-Control-Allow-Origin: *`).
- **Overlap.** This is one of several GCR launch repos (`launch-gcr`, `launching-GCR`, `launching-the-gcr`, `live-gcr`, `live-gcr-`).
