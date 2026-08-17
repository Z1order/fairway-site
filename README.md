# Fairway — website

Marketing, support and privacy pages for **Fairway**, a live golf scoring app for
iPhone. Served by GitHub Pages.

| Page | URL |
|---|---|
| Marketing | <https://z1order.github.io/fairway-site/> |
| Support | <https://z1order.github.io/fairway-site/support/> |
| Privacy policy | <https://z1order.github.io/fairway-site/privacy/> |

The first two are what App Store Connect asks for as the marketing URL and
support URL; the privacy policy URL is required for every app.

Unlike the other apps in this account, Fairway's privacy policy is not a
"collects nothing" page — a shared scorecard has to leave the device, so the
policy says exactly what goes to iCloud, who can read it, and how to have it
removed. Keep it that way: it has to match the App Privacy answers in App Store
Connect, and those declare that data is collected.

Plain HTML and one stylesheet — no build step. Edit and push, and Pages
redeploys. `.nojekyll` stops GitHub running the files through Jekyll.

This repository contains only the website. The app source lives elsewhere.

## Publishing

Pages serves `main` from the repository root, with HTTPS enforced. Push to `main`
and it redeploys within a minute:

```bash
git add -A && git commit -m "..." && git push
```
