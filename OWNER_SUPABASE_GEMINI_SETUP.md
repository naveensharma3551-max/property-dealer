# Setup Guide: Owner-Only Supabase Backend + Personal Gemini 2.5 Flash AI Agent

## Why **Supabase** Is the Best Choice (Compared to Alternatives)
| Option | Free Tier | True Owner-Only Security | Photo Storage | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Supabase (Recommended #1)** | 500 MB DB + 1 GB Storage + 50k users | **PostgreSQL RLS** (`app_admins` table — impossible to hack from frontend JS!) | Built-in | Real production property portals with owner-only posting & customer history sync |
| Firebase | Spark free tier | Security Rules (good) | Needs upgrade on some regions | Mobile apps / heavy push notifications |
| Sanity CMS | Free tier | Built-in Studio login | Built-in | Good if you only want a blog/admin studio, weaker for customer login history |
| Google Sheets | Free | Weak for public writes | No | Only tiny quick prototypes |

**Winner:** **Supabase** — Rajender logs in once from his phone or PC, uploads photos & adds/edits/deletes properties directly, and **nobody else can ever add or edit listings** even if they inspect the website code.

---

## Step 1: Connect Supabase (5 Minutes)
1. Go to [supabase.com](https://supabase.com/) and create a free project (region: **Mumbai `ap-south-1`** for fastest speed in Haryana).
2. Open **SQL Editor → New Query**, paste the full contents of [`supabase/schema.sql`](supabase/schema.sql), and click **Run**.
3. Open **Authentication → Users → Add User** and create your Owner account with:
   - Email: `jangratarun272@gmail.com`
   - Strong password (only you know it!)
4. Run this SQL query in **SQL Editor** to make ONLY that account the site owner:
   ```sql
   insert into public.app_admins (user_id, email)
   select id, email from auth.users where email = 'jangratarun272@gmail.com';
   ```
5. Open **Project Settings → API** and copy:
   - **Project URL** (`https://xxxx.supabase.co`)
   - **anon public key** *(safe for frontend; NEVER copy `service_role` key into JS!)*
6. Paste those 2 values into `SUPABASE_CONFIG` inside [`js/supabase-client.js`](js/supabase-client.js).

---

## Step 2: Connect Your Personal **Gemini 2.5 Flash** AI Agent (3 Minutes)
> **Security Rule:** NEVER paste your Gemini API key directly inside frontend `js/` files — anyone visiting the site could steal it and exhaust your quota!

Instead, this project already includes a ready-to-deploy **serverless proxy** at [`api/gemini.js`](api/gemini.js):
1. Create a free API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
2. Push the `rajender-property-dealer` folder to GitHub and import it on **[vercel.com](https://vercel.com/)** (free tier).
3. In Vercel → **Settings → Environment Variables**, add:
   - Name: `GEMINI_API_KEY`
   - Value: *(your private Gemini key)*
4. Click **Redeploy**. Your site's AI Advisor automatically connects to **`/api/gemini`** powered by **Gemini 2.5 Flash** (`gemini-2.5-flash`) with full conversation history & live Supabase property catalog context!

*(When running locally without Vercel, the AI Advisor automatically falls back cleanly to the built-in smart Haryana advisor so it never shows an error.)*

---

## Step 3: How Owner-Only Property Adding Works
- **Regular buyers / visitors:** Can browse listings, filter all 22 Haryana districts, use EMI/Stamp Duty/Unit calculators, chat with your **Gemini 2.5 AI Agent**, shortlist favorites, and submit **Applications / Email / WhatsApp** requests to sell or buy. They **never** see any Add/Edit/Delete controls.
- **Website Owner (`jangratarun272@gmail.com`):** Logs in using **Login → Owner (Supabase Auth)** on the live site. PostgreSQL RLS checks `public.is_site_owner()` on the server and unlocks **+ Add Property**, photo uploads to Supabase Storage, **Edit**, **Mark Sold**, and **Delete**!
