# ColdPrep (early version)

A web app for cold-emailing companies about internships and tracking your placement outreach. It finds companies, uses AI to judge how well you fit, drafts the email, sends it, and tracks replies.

This is the first version. The newer one is [ColdPrep](https://github.com/KhwaishAg/ColdPrep).

## What it does

- Sign up, log in and fill in a profile
- Search for companies and contacts
- Score how well your profile fits each company, with notes (Gemini)
- Draft personalised cold emails and send them over your own SMTP account
- Track applications, emails and replies from a dashboard

## Tech stack

Next.js 16, React 19, TypeScript, NextAuth, Supabase (Postgres), Google Gemini, Nodemailer, Cheerio, Zod

## Run it

```bash
npm install
```

Create `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=...
SUPABASE_SERVICE_ROLE_KEY=...
AUTH_SECRET=...
```

Then create the tables by running `supabase/migrations/001_initial.sql` in your Supabase project, and start the app:

```bash
npm run dev     # http://localhost:3000
```

Your Gemini key and SMTP details are entered inside the app, under Profile & Settings.
