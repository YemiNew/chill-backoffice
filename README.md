# CHILL Backoffice

Owner-only web console for CHILL. The interface uses a publishable Supabase key; financial reads and writes are guarded by authenticated owner checks in Supabase.

Live console: https://yeminew.github.io/chill-backoffice/

## First owner sign-in

The production project currently has no Auth users. First create the owner account from the CHILL app. Then, in Supabase Dashboard → Authentication → Users, copy that account's UUID and run this one-time statement in SQL Editor, replacing the placeholder:

```sql
update public.owner_settings
set owner_user_id = 'UUID_DU_COMPTE_AUTH'::uuid
where singleton = true and owner_user_id is null;
```

After this, sign into the console with the same account. Do not share the UUID or passwords in public chat.

## Referral policy status

Approved referral amounts and limits are displayed in the console. Referral credit, agency commission wallets, event validation and auditing are **not active in production** yet. Arb 20/21 and the listed definitions remain open; this console does not issue referral credits.
