# Objective Table Tennis Gear Advisor

A fast, zero-dependency static web page for **The TT Bro** community. It gives players a one-click AI system prompt grounded in laboratory measurements and blade/rubber physics rather than manufacturer marketing ratings.

## Structure

- `index.html` — Semantic HTML5 single-page layout + vanilla JS clipboard copy with progressive enhancement and legacy WebView fallback.
- `styles.css` — Warm studio-dark editorial theme aligned with *The TT Bro* visual identity, mobile-first for Instagram/TikTok/Facebook/YouTube in-app browsers.
- `favicon.png` & `assets/tt-bro-logo.png` — Browser tab icon and brand emblem.
- `.nojekyll` — Disables Jekyll processing on GitHub Pages.

## Before Deploying

1. Add your social profile URLs to the `href=""` attributes in `index.html` (both in the header `Follow me on` list and the `Subscribe` section).
2. Create a free account at [goatcounter.com](https://www.goatcounter.com/) and replace `YOUR_GOATCOUNTER_CODE` in `index.html` with your site code to enable private page-view and click analytics.

## Deploy on GitHub Pages

1. Push this repository to GitHub (`main` branch).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select **Branch: `main`** and **Folder: `/ (root)`**, then click **Save**.
