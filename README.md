# SAHABI — Spread the Sunnah

A monochrome fragrance storefront based on the MAZÉRAN feature set, with separate SAHABI branding and a dedicated Supabase project.

## Stack
- Static HTML/CSS/JavaScript on GitHub Pages
- Supabase Auth, Postgres and Storage
- WhatsApp click-to-chat order handoff

## Setup
1. Publish the repository root from the `main` branch in GitHub Pages.
2. Connected Supabase project: **Sahabi web** (`mwmbaeovwblxapvuhphe`).
3. Run `setup_sahabi.sql` once in Supabase SQL Editor.
4. Create an admin user in Supabase Authentication, then grant admin access:
   `insert into public.admins(user_id) select id from auth.users where email = 'YOUR_ADMIN_EMAIL';`
5. Sign in through the Admin page.
6. In Admin → Settings, enter SAHABI's official WhatsApp number, bKash details, contact and policy text before accepting orders.
7. Add categories, delivery fees and products in Admin.

## WhatsApp order flow
Confirm Order records the order in Supabase and opens WhatsApp with a prefilled order summary. The customer reviews it and taps Send. Websites cannot silently send WhatsApp messages on a customer's behalf.

## Security
- Frontend uses only the Supabase publishable key.
- Never add a service-role/secret key to this public repository.
- Admin authorization is based on the `public.admins` table and RLS.
- Database starts empty; configure admin and store settings before public launch.
