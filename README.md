# Stillwater — Breathe & Calm (website files)

Upload **everything in this folder** (including the hidden `.nojekyll` file) to the GitHub repository named exactly:

    sentanmay52.github.io

Then the app lives at https://sentanmay52.github.io/ and the privacy policy at https://sentanmay52.github.io/privacy.html

## Files
| File | What it does |
|---|---|
| `index.html` | The whole app (English + Hindi) |
| `privacy.html` | Privacy policy (Google Play needs this link) |
| `manifest.webmanifest` | Makes it installable; includes the "Calm me now" home-screen shortcut |
| `sw.js` | Offline support. Change `VERSION` whenever you upload changed files |
| `icon*.png`, `icon.svg` | App icons |
| `.nojekyll` | Tells GitHub Pages to publish the `.well-known` folder you'll add later. Don't delete it |

If `.nojekyll` doesn't upload (some file pickers hide files starting with a dot): in the repo click
**Add file → Create new file**, name it `.nojekyll`, leave it empty, and commit.

## Later: `.well-known/assetlinks.json`
PWABuilder gives you an `assetlinks.json` file when you build the Android package.
Upload it into a folder named `.well-known` in this repo so Google can confirm the app is yours.
