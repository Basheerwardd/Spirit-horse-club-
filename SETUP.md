# Spirit Horse Club — launch guide (free tiers)

This is a bilingual (Arabic/English), mobile-friendly static website prepared for GitHub + Vercel. It includes the club photos and logo supplied in the conversation, WhatsApp booking handoff, Basic Trail pricing, an admin preview, and optional Supabase integration.

## 1) Preview locally

Because this uses JavaScript modules, run a local static server from this folder (for example `python3 -m http.server 8000`) and open `http://localhost:8000`.

## 2) Publish on GitHub and Vercel — free plans

1. Sign in to GitHub and create a new repository named `spirit-horse-club` (Public or Private).
2. Upload all files and the `assets` folder from this project to the repository root.
3. In Vercel, choose **Add New → Project**, import `spirit-horse-club` from GitHub.
4. Choose **Other** as the framework preset. Leave the build command empty and set the output directory to `.` (the repository root). Deploy.
5. Vercel will provide a public `*.vercel.app` URL. Every push to the connected GitHub branch will redeploy automatically.

## 3) Enable real shared bookings and secure admin (Supabase free tier)

Without Supabase configured, booking requests still open WhatsApp and a local browser-only preview is stored in localStorage. This is not shared between devices and is not suitable as the live admin database.

1. Create a free project at https://supabase.com.
2. Open **SQL Editor**, paste all of `supabase-schema.sql`, and run it.
3. In **Project Settings → API**, copy the Project URL and anon/public key.
4. Paste them into `config.js` as `SUPABASE_URL` and `SUPABASE_ANON_KEY`.
5. In Supabase **Authentication → Users**, create the club admin user with an email and strong password.
6. Copy that user's UUID and run this SQL (replace the placeholder):
   `insert into public.admin_users (user_id) values ('PASTE-AUTH-USER-UUID-HERE');`
7. Commit the updated `config.js` to GitHub. Vercel will redeploy.
8. Open the website footer's **ADMIN** link and sign in with the Supabase admin email/password.

The anon key is intended for browser use. Never place a Supabase `service_role` key in this website.

## Current site content

- Brand: Spirit Horse Club
- Tagline: Where the Hooves Meet Hearts
- Languages: English and Arabic (RTL)
- WhatsApp booking number: +962 79 893 9767
- Basic Trail: approximately 6 km
- Pricing: 1 rider 10 JOD; 2 riders 15 JOD (limited-time offer); 3 riders 20 JOD (limited-time offer)
- Prices are shown as group totals. Booking requests are not confirmed until the club replies.
- Map screenshot is labelled as a reference only; exact route geometry should be verified with the stable before publishing it as a navigable route.

## Before public launch

- Confirm exact route length and route line, operating days/times, age/weight/safety rules, and whether helmet/equipment is included.
- Confirm if group prices are total prices (this build assumes yes).
- Replace or supplement stock-free design imagery only with media the club owns or has permission to use. Current gallery includes the photos provided by the user.
- Consider compressing the large map reference image for faster mobile loading.
