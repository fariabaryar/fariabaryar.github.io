# SlurpO’Klok — Free Website (GitHub Pages)

This is a simple, one-page website for your ramen station. You can host it **free** on GitHub Pages.

## 1) Create your GitHub account
- Go to https://github.com and sign up.
- Verify your email.

## 2) Create the repository
Option A (recommended): **username.github.io**
- Replace `username` with your GitHub username.
- Click **New repository** → Name: `username.github.io` → Public → Create.

Option B (project site):
- Name it anything, e.g., `slurpoklok-site`.
- You’ll get a URL like: `https://username.github.io/slurpoklok-site/`.

## 3) Upload the site files
- Download the ZIP attached in ChatGPT.
- On GitHub, open your new repo → **Add file** → **Upload files**.
- Drag **index.html** and **styles.css** (and this README) into the upload area.
- Click **Commit**.

## 4) Turn on GitHub Pages (if you used Option B)
- Repo **Settings** → **Pages**.
- **Source**: “Deploy from a branch”.
- Branch: `main` (or `master`), Folder: `/root`.
- Save. Wait 1–2 minutes; your site goes live.

*(If you used Option A: `username.github.io`, Pages turns on automatically.)*

## 5) Customize your site
- Open `index.html` in the GitHub editor and change:
  - WhatsApp number in the `Order on WhatsApp` link (format: `92XXXXXXXXXX`).
  - Foodpanda URL (# line) once you have it.
  - Prices and descriptions.
  - Social links: Instagram/Facebook handles.
  - Hours.
- Commit your changes. Refresh your site.

## 6) Optional: Custom domain later
- Buy a domain from any registrar (e.g., `.com` or `.pk`).
- In repo → **Settings** → **Pages** → Custom domain.
- Add DNS `A` records to GitHub Pages IPs & a `CNAME` record (registrar panel).

## 7) Link it everywhere
- Instagram: Edit Profile → Website = your site URL.
- Facebook Page: About → Website.
- WhatsApp Business: Add website in profile.
- Foodpanda: Add in restaurant description (if allowed).

## Quick edits
- Text only? Edit `index.html`.
- Styles? Edit `styles.css`.

## Notes
- Keep images small for fast load.
- You can add sections (e.g., Hotpot) by copy-pasting an `<article class="card">…</article>`.
