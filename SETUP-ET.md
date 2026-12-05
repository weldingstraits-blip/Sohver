RISKIKULLER WEBSITE + ADMIN DASHBOARD

Files
- index.html: public site with Supabase registration, login, personal referral code and ride request form.
- admin.html: separate admin dashboard for users, referral codes and ride requests.

Supabase project
- URL: https://ifzomoacjvujalzimbqk.supabase.co
- Publishable key is embedded in the frontend. It is designed to be public; RLS policies protect the data.
- Never add a service_role or secret key to either HTML file.

Deploy
Upload the contents of this folder to the existing Netlify site `riskikuller` as the publish directory. The admin page will be at /admin.html.

IMPORTANT: make the first admin
1. Create your own account on the public website using the initial code SOHVER-START.
2. In Supabase Dashboard open Authentication > Users and select your account.
3. Set the user's app_metadata JSON to: {"role":"admin"}. Do not put this in user_metadata.
4. Sign out and sign in again at /admin.html.

Registration requires an active referral code. The initial company code SOHVER-START is active and has no referring user. Every successful registration receives a unique permanent SOHVER-XXXXXXXX code.

Security notes
- RLS is enabled on all public tables.
- Customers can read only their own profile, referral code and ride requests.
- Admin policies check the JWT app_metadata role.
- Frontend only contains a publishable key.
- Supabase Auth email confirmation settings determine whether new users must verify their email before signing in.

## Referral customer visibility

To show clients who joined through a customer's personal referral link in the customer dashboard, add this Supabase RLS policy:

```sql
create policy "Referrers can read referred profiles"
on public.profiles
for select
to authenticated
using (referred_by_user_id = auth.uid());
```

Current limitation
The files are prepared and database migrations are applied. They have not yet been published to Netlify from this session because the available Netlify connection exposes project management and deploy inspection, but no file-upload/deploy action. Upload this folder to the existing Netlify site to publish.
