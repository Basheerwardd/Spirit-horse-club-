# Spirit Horse Club loyalty setup

## What is already connected
- Supabase project: `drypygactlwvbierwpiz`
- Browser configuration is in `config.js` and uses the public publishable key only.
- Database tables, RLS policies, point-award/reward functions, audit log, and duplicate-award protection have been installed.
- Customer page: `/loyalty.html`
- Staff page: `/staff.html`

## Required Supabase dashboard setup

### 1. Enable customer email OTP
The customer loyalty page now signs in with email and a one-time verification code. No SMS provider or phone-number verification is required.
1. In Supabase Dashboard, open Authentication → Sign In / Providers → Email.
2. Make sure Email provider is enabled and email OTP is allowed.
3. Check Authentication → Email Templates and keep the one-time code template using the `{{ .Token }}` variable.
4. In Authentication → URL Configuration, add the deployed website URL to Site URL and the allowed redirect URLs.

Supabase's built-in email sender can be used for initial testing, subject to its sending limits and deliverability restrictions. If usage grows, configure a custom SMTP provider in Supabase. That is optional for testing and may have its own pricing. No SMS provider is needed.

### 2. Create the owner/staff login
1. Open Authentication → Users and create an account for the owner/staff member using email and a strong password.
2. Copy that user's UUID.
3. In SQL Editor, run the following, replacing the placeholder UUID:
   ```sql
   insert into public.admin_users(user_id) values ('USER-UUID-HERE')
   on conflict (user_id) do nothing;

   insert into public.staff_users(user_id, role, active) values ('USER-UUID-HERE','owner',true)
   on conflict (user_id) do update set role='owner', active=true;
   ```
4. For another employee, create an Auth user and insert their UUID into `staff_users` with role `staff`. Do not add ordinary employees to `admin_users`.

### 3. Test the flow
1. Open `/loyalty.html`, register using a phone number you control, and verify the SMS code.
2. Open `/staff.html` on a phone with a camera and sign in as the authorized employee.
3. Scan the customer's QR code.
4. After a completed, paid ride, press “Add point”.
5. Confirm the customer card shows the new point. After five paid completed rides, one free Basic Trail reward is created.
6. Redeem a reward only when the free trail is actually provided.

## Security notes
- Never add a Supabase secret/service-role key to the browser or GitHub.
- Customer profiles, visit history, and rewards are protected with Row Level Security.
- Only active staff or admins can use the QR lookup, award-point, and reward-redemption functions.
- Award requests carry an idempotency UUID to prevent accidental repeated taps in the same scan session.
- The QR token is private to the customer account; do not post it publicly or share screenshots of it.

## Deployment
The repository is static HTML/JavaScript. A connected Vercel deployment should redeploy after the GitHub commits. Verify the deployment URL and test on HTTPS; camera access requires a secure origin.
