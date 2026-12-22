# Maharashtrian Paurohitya Commercial Website (Vercel Preview)

Self-contained, interactive preview package ready for instant deployment on **Vercel**.

## Included Files
- `index.html` — Full interactive application (3D-style Wada Hero with Static Fallback, English/Marathi/Hindi switcher, 4-step Puja Booking Wizard with 15-min hold timer, Puja Samagri Ecommerce with atomic stock checks & Pune/PCMC shipping math, Online Consultations with private links, and live Admin KPIs + CSV Export).
- `vercel.json` — Production security headers, clean URLs, and SPA route fallback.

## Option 1: Deploy via Vercel CLI (Fastest — ~30 seconds)
1. Extract this ZIP folder.
2. Open a terminal inside the extracted folder.
3. Run:
   ```bash
   npx vercel --prod
   ```
4. Accept the default prompts (Framework Preset: **Other**, Root Directory: `./`, Build Command: *empty*, Output Directory: `./`).

## Option 2: Deploy via Vercel Dashboard (GitHub)
1. Push the extracted files to a GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Leave **Framework Preset** as **Other** (no build command needed) and click **Deploy**.
