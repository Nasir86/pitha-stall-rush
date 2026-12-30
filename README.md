# Pitha Stall Rush · পিঠার দোকান

A cozy bilingual Bangladeshi winter-street-food cooking game made with plain HTML, CSS, and JavaScript.

## Play locally

Extract the ZIP and open `index.html` in a browser. No installation or backend is required. For clipboard and web-sharing features, use HTTPS hosting; sharing while offline copies the score text.

## Publish for free on GitHub Pages

1. Sign in to GitHub and create a new public repository named `pitha-stall-rush`.
2. Extract the downloaded ZIP. Upload `index.html`, `game.js`, `stall.webp`, `README.md` and `.nojekyll` directly into the repository root. If your file manager hides `.nojekyll`, you can omit that optional file.
3. Commit the files to the `main` branch.
4. Open the repository's **Settings > Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**, then `main` and `/(root)`. Click **Save**.
6. Once GitHub reports deployment success, the game address should be `https://YOUR_USERNAME.github.io/pitha-stall-rush/` (replace YOUR_USERNAME with your GitHub username).

Official documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Features

- English and Bangla interface, orders, instructions, names, and numerals.
- 90-second shifts, recipe selection and toppings, customer patience and tips.
- Bhapa, chitai, and unlockable patishapta.
- Upgrade shop and saved earnings, high score, progress and preferred language using browser localStorage.
- Score sharing to WhatsApp, X, Telegram, Facebook and native share where supported; a copy option is included. Facebook shares the link rather than pre-filling score text, so copy the score to paste into your Facebook post. Sharing uses the actual hosted URL automatically.
- All game assets and logic are included. There are no API keys, external packages, or required server services.

## Files

- `index.html`: Game layout and CSS.
- `game.js`: Game mechanics, localization, score sharing.
- `stall.webp`: Original stall background.
- `.nojekyll`: Optional static publication marker.

Progress is device- and browser-specific, not an online account. Scores are local, not verified by a server or public leaderboard.
