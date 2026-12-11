# 나라별 라이브캠 — Livecam site

Static site. Open `index.html` directly, or deploy to Vercel via GitHub.

## Files
- `index.html` — the site (621 cameras, 82 countries, 407 live, as of the last rebuild; data is embedded in the page)
- `destinations.json` — 272 verified skilivecam destinations (skilivecam verified URLs 174/1,000, rest in progress)
- `destinations_worldwide.json` — 361 additional worldwide entries

## Publish: GitHub + Vercel
1. Create a new GitHub repo (e.g. `livecam`), push this folder to it.
2. In Vercel, Import Project → select the GitHub repo → Framework: Other / no framework → Deploy.
3. No build command, no environment variables needed. Output is the repo root.
4. Every push to the repo's main branch redeploys automatically.

No personal information is in this repo. Camera playback is by embed/link to the original publisher only; nothing is rehosted.
