# CannAssist UK — Medical Terpene & Strain Journal

A private, PIN-locked Progressive Web App (PWA) for UK medical cannabis patients to browse a 150-strain formulary library, log personal trial outcomes, match effective terpenes, and share live batch notes with the community.

## Features

- **UK Medical Strains Library:** Search, filter by UK clinic/dispensary, and sort by name, price, or THC %. Includes portrait `3:4` Art Deco botanical artwork mapped to Indica, Sativa, and Hybrid types.
- **Private PIN-Locked Vault:** Favourites, custom strains, trial logs, and batch photos are stored locally in your browser behind a custom PIN.
- **Terpene Pattern Matcher:** Dynamically tracks and charts the lead terpenes from strains you rate as **"Worked Great"**.
- **UK Clinic Education Guide:** Reference guidance on dry herb vaporisation, vape cartridges, sublingual oils, capsules/pastilles, and UK legal/travel essentials.
- **Optional Firebase Cloud Sync & Live Community:** Sign in with email to sync favourites, logs, and custom strains across devices and post to the live UK patient notice board.
- **Offline Support & JSON Backup:** Works offline via Service Worker caching (`sw.js`) and includes one-click `.json` export/import to move your vault between devices.

## Files

- `index.html` — Single-file PWA interface, styles, local vault, and Firebase integration
- `strains.json` — UK medical strain library data
- `sw.js` — Service worker for offline caching (`cannassist-uk-v3`)
- `manifest.json` / `icon.svg` — PWA install metadata and app icon
- `indica.jpeg`, `sativa.jpeg`, `hybrid.jpeg` — Portrait Art Deco botanical fallback cards

## Medical & Pricing Disclaimer

Prices (£/10g or unit) and formulary details are indicative guides and change frequently—always verify live stock and pricing with your clinic or dispensary. CannAssist UK is a personal tracking journal and does not provide medical advice. Always follow your GMC-registered specialist clinician's instructions.
