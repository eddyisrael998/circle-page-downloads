# Circle Page — Official Download Website & PC Web App (Auto-Synced with GitHub!)

This repository includes a root `netlify.toml` that automatically publishes **both** your Download Website and your PC Web Version from a single GitHub push:

- **Download Website:** `https://circlepage-app.netlify.app/` (from `download-site/`)
- **PC / Laptop Web App:** `https://circlepage-app.netlify.app/pc/` (from `web-pc/`)

## One-Time Setup to Auto-Update on Every GitHub Push

1. Open **[app.netlify.com](https://app.netlify.com)** and click your **`circlepage-app`** site.
2. Go to **Site configuration → Build & deploy → Continuous deployment → Link repository**.
3. Choose **GitHub** and select your Circle Page repository (`main` branch), then click **Save**.
   *(Leave build settings empty/default — Netlify automatically reads `netlify.toml`!)*

From then on, **every time you push to GitHub**:
1. **Netlify** automatically updates `https://circlepage-app.netlify.app/` AND `https://circlepage-app.netlify.app/pc/`.
2. **GitHub Actions** automatically builds the signed `CirclePage.apk` and updates the download button live.
3. Your **Admin Dashboard** broadcast automatically notifies students as soon as the green tick completes!

## Support Contact Shown on the Site
- **Company:** Circlora Technologies
- **WhatsApp:** `0743 840 105` (`https://wa.me/254743840105`)
- **Email:** `circloratechnologies@gmail.com`
