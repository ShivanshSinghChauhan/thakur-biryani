# Thakur Biryani Co. – Website

One-page, mobile-first website (the "Spinning plate" design). It's plain HTML + CSS with no build step and no JavaScript, so GitHub Pages can host it for free.

## Folder

```
thakur-biryani-website/
├── index.html        ← the whole page (HTML + CSS)
├── .nojekyll         ← tells GitHub Pages to serve files as-is
├── README.md
└── assets/           ← logo, WhatsApp QR, dish photos (already compressed)
```

## Host on GitHub Pages (free)

1. Create a new **public** repository on GitHub, e.g. `thakur-biryani`.
2. Upload everything inside this folder to the repo root (index.html must be at the top level).
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder: `/ (root)` → Save.
4. After about a minute the site is live at `https://<your-github-username>.github.io/thakur-biryani/`.

### Prompt you can give Claude Code

> This folder is a static website (index.html + assets). Create a new public GitHub repository called `thakur-biryani`, push these files to the `main` branch, and enable GitHub Pages from the `main` branch root. Then give me the live URL. Don't change the design or text.

## Before going live: edit these in index.html

- `[PRICE]`: Kesariya Nawabi Phirni price (search for `[PRICE]`).
- After you know the live URL, change `og:image` to the full address, e.g.
  `https://<user>.github.io/thakur-biryani/assets/chicken-dum-biryani.jpg`.
  This makes the photo show when the link is shared on WhatsApp.

## Contact links already wired

- WhatsApp order button: `https://wa.me/message/MDU4TCENKRQUK1`
- Call button: `tel:+918090181797`

## Optional: your own domain

Buy a domain (e.g. thakurbiryani.in), add a `CNAME` file with the domain name in it, and point the domain's DNS to GitHub Pages (Settings → Pages → Custom domain shows the exact records).
