# Glow — Beauty Product Tracker

Personal skin & beauty product inventory app. Track expiries, cost-per-use, reactions, and get smart insights on what to repurchase.

**Fully local** — all data stored in your browser (no server, no sync across devices unless you manually export/import).

## Features
- **Product registry** — add skincare, makeup, fragrance with photos, expiry, price, rating
- **Expiry alerts** — grouped by urgency (expiring now, within 3 months, all good)
- **Cost per use** — price ÷ number of times used
- **Usage logging** — tap +1 to track each use + skin reactions
- **Buy checker** — before buying something new, check if you already own it / it's expired / you're not using similar products enough
- **Insights** — total spend, average monthly spend, most-reached-for products, skin reaction patterns
- **Backup** — export to JSON locally, or back up to GitHub Gist (requires a fine-grained GitHub token, Gist-only scope)

## Install
Clone this repo and open `Glow.html` in your browser on desktop or mobile.

Or deploy to GitHub Pages:
1. Create an empty GitHub repo
2. Push Glow.html
3. Enable Pages in Settings
4. Access via the resulting github.io URL

See [SETUP.md](SETUP.md) for detailed steps.

## Storage
- Data lives in browser localStorage (private, local-only)
- ~5–10MB capacity; images are auto-compressed to ~50KB each
- One browser ≠ another (phone ≠ mac ≠ different browser profile)
- Backup & restore via Export/Import or GitHub Gist

## Tech
Single-file HTML app (no build, no dependencies except CDN fonts & icons). Works offline after load.
