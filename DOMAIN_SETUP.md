# Personal Domain & Production Security Guide — Rajender Property Dealer

## 1. Recommended Personal Domains
Register one short domain on **Cloudflare Registrar**, **GoDaddy**, **BigRock**, or **Hostinger**:
- `rajenderproperty.in` (Best local trust for Haryana searches)
- `rajenderestates.in` (Strong luxury identity for cards & hoardings)
- `assandhproperty.in` (Targets Assandh & Karnal 132039 buyers)
- `rajenderpropertydealer.com` (Ideal for NRI investors)

## 2. Go Live Free With HTTPS (10 Minutes)
1. Sign up free at **Netlify** (`netlify.com`), **Vercel**, or **Cloudflare Pages**.
2. Drag & drop the `rajender-property-dealer` folder (or push to GitHub and import).
3. Add your personal domain under **Domains** and point DNS records (`A` / `CNAME`).
4. Free SSL (HTTPS) turns on automatically.

## 3. Connect Live Backend Services for Real Production Traffic
This client-ready package works completely right now using local browser storage and demo OTP codes. When handing over for public multi-user production:
1. **Real SMS OTP, Email OTP & Google OAuth:** Connect **Firebase Auth** or **Supabase Auth** (free tier available) and replace the demo OTP generator in `js/app.js`.
2. **Real Shared Property Database & Photos:** Store listings in **Firestore** or **Supabase Postgres** + Storage bucket with Row-Level Security so users can edit/delete ONLY their own `ownerKey` listings.
3. **Silent Instant Email Alerts:** Create a free key at **Web3Forms** or **Formspree** and paste the endpoint into `DEALER.emailWebhookUrl` inside `js/data.js` so every Email Request & Application Form auto-emails `jangratarun272@gmail.com` silently (in addition to Gmail Web, mailto, Copy, and WhatsApp).
4. **Live Cloud LLM AI Agent (Optional):** Deploy a tiny Cloudflare Worker / Vercel serverless route calling Gemini API or OpenAI API and paste its URL into `AI_CONFIG.endpoint` inside `js/ai-agent.js`. Keep your API key strictly on the server (never inside frontend JS).
