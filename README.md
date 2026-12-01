# Anniversary Wishing Website — Sumit & Ankita (5th)

Plain HTML/CSS/JS — no build step.

## Edit in VS Code
1. Unzip and open the folder in VS Code (`code .`).
2. Install **Live Server** (suggested automatically) → right‑click `index.html` → *Open with Live Server*.
3. Files: `index.html` (sections & text), `css/style.css`, `js/main.js` (card text `CARDS`, captions `CAP`, timeline, effects).
4. Replace photos in `assets/images/` (keep names, or edit `IMG` at the top of `main.js`); song is `assets/audio/anniversary-song.mp3`.
5. Own pictures for the 5 "Swipe through your story" cards: copy them to `assets/images/` and fill `CARD_IMG` in `main.js`, e.g. `["assets/images/a.jpg",null,...]`.

## Deploy on Vercel
- **Fastest:** install Node, then in this folder run `npx vercel` (then `npx vercel --prod`). Framework preset: *Other*; no build command; output directory: `.` (root).
- **Or:** push to GitHub → vercel.com → *Add New Project* → import → Deploy.
- Share the `https://….vercel.app` link on WhatsApp.

## Round trip
Zip the folder again after edits and send it back to Claude to continue upgrading.
