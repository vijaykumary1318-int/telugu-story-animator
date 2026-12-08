# 🪔 Telugu Moral Story Animator

A single-page, browser-based 2D animated Telugu moral story ("నిజాయితీ" – *Honesty*), about 2 minutes long.
No build step, no server, no API keys: just open `index.html`.

## Features
- 8 animated scenes, 9:16 vertical format (Indian storybook-style cartoon)
- Characters walk, bend to pick up objects, hand items over, gesture and show emotions
- Lip-flap while speaking, expressive faces (happy, sad, surprised)
- Telugu subtitles (yellow, outlined) with speaker name labels
- Telugu voice-over through the browser's text-to-speech (`te-IN` voice if the device has one)
- Generated background music and an animated moral end card (నీతి)
- Switchable Telugu subtitle font (Ramabhadra, Mallanna, Mandali, Noto Sans Telugu, Tenali Ramakrishna)

## Run locally
Open `index.html` in Chrome, Edge or Safari and press **Play demo**.

## Publish a live link (GitHub Pages)
1. Push this folder to a GitHub repository.
2. Repository → **Settings → Pages**.
3. Source: **Deploy from a branch**, Branch: `main`, Folder: `/ (root)` → **Save**.
4. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Notes
- Telugu voice depends on the device. Android Chrome usually has one; if none is found, timed subtitles play without voice.
- Fonts load from Google Fonts, so an internet connection is needed for the font styles.
- To change the story, edit the `SC` array in `index.html` (narration, dialogues, and the action steps for each line).

## Tech
Plain HTML, CSS, JavaScript, inline SVG, Web Speech API, Web Audio API.
