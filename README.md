# skyl-legal

Public privacy policy and Terms of Service for the **Skyl** app, hosted on **Cloudflare Pages** at [skylstudios.com](https://skylstudios.com).

- `/` — landing page with links to both documents
- `/privacy` — Skyl Privacy Policy
- `/terms` — Skyl Terms of Service
- `/assets/style.css` — shared stylesheet

Source markdown lives in the Skyl app repo:
- `app/PRIVACY_POLICY.md`
- `app/TERMS_OF_SERVICE.md`

When you update the markdown in the app repo, also update the HTML in this repo and redeploy.

---

## Deploy to Cloudflare Pages

### Option A — Direct upload (fastest)

1. Sign in to [Cloudflare Dashboard](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Project name: `skyl-legal`.
3. Drag the entire `skyl-legal` folder into the uploader.
4. Click **Deploy**.
5. After deploy, go to **Custom domains** → **Set up a custom domain** → enter `legal.skylstudios.com` (or `skylstudios.com` if you want the legal pages at the root).
6. Cloudflare will add the DNS record automatically (since skylstudios.com is already on Cloudflare DNS).
7. Wait for the SSL certificate to issue (~1-2 minutes).

### Option B — Git integration (recommended for ongoing updates)

1. Push this folder to a GitHub repo, e.g. `connerwestgarde/skyl-legal`.
2. In Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Authorize Cloudflare's GitHub app and select the `skyl-legal` repo.
4. Build settings:
   - **Framework preset:** None
   - **Build command:** (leave empty)
   - **Build output directory:** `/` (root)
5. Click **Save and Deploy**.
6. Go to **Custom domains** → add `legal.skylstudios.com` (or your preferred hostname).

Future updates: edit the HTML, push to `main`, Cloudflare auto-deploys.

### Option C — Wrangler CLI

```bash
npm install -g wrangler
wrangler login
cd skyl-legal
wrangler pages deploy . --project-name=skyl-legal
```

---

## Final URLs

After deployment, your App Store Connect and Google Play Console should point to:

- **Privacy Policy:** `https://legal.skylstudios.com/privacy`
- **Terms of Service:** `https://legal.skylstudios.com/terms`

(Adjust the hostname to match what you bound in Cloudflare Pages.)

---

## Local preview

This is a static site — no build step. Open `index.html` in a browser, or run a tiny local server:

```bash
cd skyl-legal
python3 -m http.server 8080
# visit http://localhost:8080
```

---

## Files

```
skyl-legal/
├── index.html            # Landing page
├── privacy/
│   └── index.html        # Privacy Policy
├── terms/
│   └── index.html        # Terms of Service
├── assets/
│   └── style.css         # Shared stylesheet
├── _headers              # Cloudflare Pages security headers
├── _redirects            # Cloudflare Pages redirect rules
└── README.md
```

---

## Security headers (already configured in `_headers`)

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY` (prevents clickjacking)
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: geolocation=(), microphone=(), camera=()` (this site uses none of those)
- `Content-Security-Policy: default-src 'self'; script-src 'none'` (no JS at all — pure static HTML)
- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload` (force HTTPS)

---

## Updating the policy

1. Edit `app/PRIVACY_POLICY.md` (or `app/TERMS_OF_SERVICE.md`) in the Skyl app repo.
2. Mirror the changes into `skyl-legal/privacy/index.html` (or `terms/index.html`).
3. Update the "Effective date" / "Last reviewed" line at the top of both the markdown and HTML.
4. Push to GitHub (Option B) or `wrangler pages deploy .` (Option C).
5. Update the App Store Connect nutrition label if you changed what data you collect.

---

## Questions

Email `privacy@skylstudios.com` or `team@skylstudios.com`.
