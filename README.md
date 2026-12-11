# Laulik

Guitar songbook for the phone: chords above the words, transpose, capo, simpler chords, auto-scroll, page-turner pedal. Installable app (PWA), works offline.

**Live:** https://mitokafander.github.io/laulik/

## Install on the phone

- **Android (Chrome):** open the link, menu ⋮ → *Add to Home screen* / *Install app*.
- **iPhone (Safari):** open the link, Share → *Add to Home Screen*.

## Your songs

Songs you paste in are stored in that browser/app only (`localStorage` key `laulik.v1`). They are **never** in this repo. Use *Back up or move your songs* at the bottom of the song list to copy them out or restore them.

## What is in the repo

- `index.html` – the whole app (one file). The playlist sits between `/*PLAYLIST*/` and `/*END*/`: title, artist, length, chord-page link, key, capo, chord names, rating. **Chord facts only – never lyrics.**
- `sw.js` – offline cache. **Bump `VERSION` on every change**, otherwise phones keep the old copy longer.
- `manifest.webmanifest`, `icons/` – install info and icons.

## Update

Edit `index.html`, bump `VERSION` in `sw.js`, commit and push to `main`. GitHub Pages publishes from `main` in a minute. An installed app picks the new version up on the second start after the push (first start fetches it in the background).
