# Tripura Mocktest — starter platform

A responsive Next.js web app with Supabase student authentication/database, free and paid test catalogue, Razorpay order creation + signature verification, and a basic timed exam screen. The web app is installable as a PWA on supported Android browsers. A native Android package can be built later using Capacitor.

## Important status
This is a working **starter codebase**, not a deployed production service. It needs your Supabase and Razorpay accounts, environment variables, database setup, admin question-management screens, secure server-side grading, testing, and deployment before real students or payments use it. Never publish your Razorpay secret or Supabase service-role key.

## 1. Install
- Install Node.js 20 or later.
- Extract this project.
- Run `npm install`.
- Copy `.env.example` to `.env.local` and fill in your keys.

## 2. Supabase
- Create a project at https://supabase.com.
- In SQL Editor, run `supabase/schema.sql`.
- Copy Project URL and anon key into `.env.local`.
- Copy service_role key into `SUPABASE_SERVICE_ROLE_KEY` (server only; never expose it in browser).
- In Authentication settings, configure email confirmation and your production redirect URL.\n- To enable mobile + OTP, enable Phone provider under Authentication > Sign In / Providers, configure an SMS provider (such as Twilio) and its credentials, and set SMS templates/rate limits. Phone numbers must include country code, e.g. +91XXXXXXXXXX.
- Register your own account, then find its UUID in Authentication > Users.
- Run the admin promotion SQL at the bottom of schema.sql with your UUID.

## 3. Razorpay
- Create a Razorpay account at https://razorpay.com.
- Start with test-mode API keys.
- Set `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, and `NEXT_PUBLIC_RAZORPAY_KEY_ID`.
- Before going live, configure webhooks and reconcile payment state server-side. Test all success, failure, duplicate and abandoned payment cases.

## 4. Run locally
```bash
npm run dev
```
Open http://localhost:3000.

## 5. Publish tests
Insert test rows and question rows into `tests` and `questions`. `price_paise=0` means free; e.g. ₹25 means `2500`. Set `is_published=true` only when ready.

Example test:
```sql
insert into public.tests(title,exam,description,duration_minutes,total_questions,price_paise,is_published)
values ('ATO Practice Test 01','TPSC ATO','Sample test for students',30,2,0,true);
```
Then add questions using the generated test UUID. `options` is a JSON array, for example `["Option A","Option B","Option C","Option D"]`. `correct_option` is zero-based (A=0, B=1, etc.).

## 6. Android
The site is PWA-ready: deploy it over HTTPS, open it in Chrome on Android, then choose “Install app” / “Add to Home screen”. For a Play Store APK/AAB, wrap the deployed PWA using Capacitor and complete Android signing and Play Console setup.

## 7. Before production (required)
- Build an admin-only interface and enforce role checks on every admin API.
- Move grading to a trusted server endpoint. Do not send correct answers to students before submission; the current starter schema/client must be hardened before a live exam.
- Validate test access and attempt limits server-side.
- Add exam autosave, resume/expiry, server-authoritative timer, randomization, negative marking, result reports and leaderboard.
- Add payment webhook verification and idempotency; never rely only on the browser callback.
- Review and tighten RLS policies; add abuse protection, backups, privacy policy, terms, refund policy and support contact.
- Conduct security and load testing before admitting real students.
