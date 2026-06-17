# Wise GeoTag

A blue-and-red, Apple-style geo-tagging web app for Wise Homeopathy. The frontend is a single static page hosted free on **GitHub Pages**. It talks to a **Google Apps Script** API, which stores location data in a **Google Sheet**. Photos and videos are tagged entirely in your browser and never uploaded anywhere.

```
GitHub Pages (index.html)  ──fetch──▶  Apps Script API (Code.gs)  ──▶  Google Sheet
        frontend                          PIN + token security          location data
```

---

## What it does

- **JPG, PNG, MP4** geo-tagging — GPS, address, doctor, copyright, all keywords (Wise GeoTagger engine)
- **Multiple locations** stored in a Google Sheet, two-way sync with the app
- **PIN login** — password lives in Apps Script, not in the public page
- **Custom rename + numbering** on download
- **Optional image resize** (Original / 75% / 50% / 1080px / 1920px)
- **Reframe / aspect-ratio prompt** generator — toggle on/off in Settings
- **Verify tab** — read back embedded metadata to confirm tagging
- Files are processed **on your device** — the sheet only ever stores location text

---

## Part A — Set up the backend (Apps Script + Sheet)

1. Go to **https://script.google.com → New project**.
2. Replace the default code with the contents of **`Code.gs`**.
3. Run the **`setup`** function (pick it from the dropdown → Run). Approve permissions. This creates the data sheet, seeds the Wise Homeopathy location, and sets the default PIN **1947**.
4. Change the PIN: add a temporary function, run it once, then delete it:
   ```js
   function changeMyPin(){ setPin('2468'); }   // your own PIN
   ```
5. **Deploy → New deployment → Web app**
   - **Execute as:** Me
   - **Who has access:** Anyone
   - Click **Deploy**, authorise, and **copy the Web app URL** (ends in `/exec`).

> "Who has access: Anyone" makes the *API endpoint* reachable from your GitHub Page. The app is still protected by the PIN, and no file data is ever sent to it.

## Part B — Put the frontend on GitHub Pages

1. Open **`index.html`** and paste your `/exec` URL into the config line near the top of the `<script>`:
   ```js
   const API_URL = 'https://script.google.com/macros/s/XXXXXXXX/exec';
   ```
2. Create a new GitHub repo (e.g. `wise-geotag`). Upload **`index.html`** and **`.nojekyll`**.
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / root → Save.**
4. Wait ~1 minute. Your app is live at:
   ```
   https://YOUR-USERNAME.github.io/wise-geotag/
   ```
5. Open it, enter your PIN, and add it to your phone's home screen.

---

## Replacing the logo (10 slots)

Dummy navy/red "W" placeholders are already in `/assets`. To use your real logo, export it at each size below and **upload with the exact same filename** to the `assets` folder in GitHub — overwrite, don't rename. Nothing in the code needs to change.

| # | File (in `/assets`) | Size (px) | Aspect ratio | Where it appears |
|---|---|---|---|---|
| 1 | `favicon-32.png` | 32 × 32 | 1:1 | Browser tab icon |
| 2 | `apple-touch-icon-180.png` | 180 × 180 | 1:1 | iOS "Add to Home Screen" icon |
| 3 | `icon-192.png` | 192 × 192 | 1:1 | Android home-screen icon (PWA) |
| 4 | `icon-512.png` | 512 × 512 | 1:1 | PWA splash / app store style icon |
| 5 | `icon-maskable-512.png` | 512 × 512 | 1:1 | Android adaptive icon — keep your logo inside the centre 64% safe zone; OS may crop to circle/squircle |
| 6 | `logo-login-256.png` | 256 × 256 | 1:1 | Big logo badge on the login screen |
| 7 | `logo-topbar-144.png` | 144 × 144 | 1:1 | Small badge in the app header |
| 8 | `logo-wordmark-600x160.png` | 600 × 160 | 3.75:1 | Horizontal logo lockup at the top of Settings |
| 9 | `og-image-1200x630.png` | 1200 × 630 | 1.91:1 | Preview image when the link is shared on WhatsApp / iMessage / Slack |
| 10 | `logo-watermark-640x160.png` | 640 × 160 | 4:1 | Reserved — transparent-background stamp for future "watermark my photos" option |

**Tips for clean exports**
- Square icons (#1–7): export with no padding baked in if your logo is already a contained mark; if it's a wordmark, leave ~10% breathing room on each side.
- The maskable icon (#5) specifically needs your subject kept inside the **centre 80%** — Android may mask the outer edge into a circle.
- Wordmark and watermark (#8, #10): export as **PNG with a transparent background**, logo content vertically centred.
- Keep each file under ~500 KB so the app loads quickly on mobile data.



1. **Tag** — pick the location, add photos/videos, set rename + options, tap **Tag & download**.
2. **Locations** — add / edit / delete locations; everything syncs to the Google Sheet.
3. **Verify** — drop a tagged file to confirm the GPS and metadata are embedded (especially useful for MP4, which Windows Explorer can't display).
4. **Settings** — turn the reframe/aspect-ratio prompt tool on or off.

### Editing locations in the sheet directly
Columns: `ID · Name · Latitude · Longitude · Address · Keywords · Phone · Doctor · Copyright · Active · Updated`. Set **Active** = `FALSE` to hide a location. Keywords is one comma-separated cell. Tap **Refresh from sheet** in the app to pull changes.

---

## Free hosting alternatives (all private + free)

GitHub Pages is the simplest. If you ever want something else, the same single `index.html` works as-is on:

- **Cloudflare Pages** — connect the repo, zero config, custom domain free
- **Netlify** — drag the folder onto the dashboard
- **Vercel** — import the repo

All keep the same Apps Script backend, so the PIN and Google Sheet stay exactly the same.

---

## How the CORS / security works

- The frontend calls the API with a simple `fetch` POST (text body), which avoids a CORS preflight. Apps Script's `/exec` endpoint returns permissive CORS for these requests.
- The **PIN is never stored in the page**. It is checked server-side in Apps Script, which returns a temporary session token (6 hours) that the browser holds in memory only.
- Re-deploy after any code change: **Deploy → Manage deployments → Edit → Version: New**.
- PNG is converted to JPG when tagged (EXIF/GPS needs JPEG). MP4 metadata is injected without re-encoding, and chunk offsets are auto-corrected so the video stays playable.

---

## Troubleshooting "Incorrect PIN"

If the website says your PIN is wrong even after running `setPin()`, it's almost always one of these — in order of likelihood:

**1. You're testing in the wrong Apps Script project.** If you ever created a second project, or copy-pasted `Code.gs` into a new one by mistake, `setPin()` updates the PIN in *that* project only. Confirm the project the website actually uses by comparing `Deploy → Manage deployments` URL against `API_URL` in `index.html`. Then run this in the editor:
```js
function checkStatus(){ Logger.log(JSON.stringify(api_status_())); }
```
Run it, check the log. If `pinConfigured` is `false`, this project has never been set up — you're in the wrong one.

**2. You typed the PIN directly into Script Properties instead of running `setPin()`.** Apps Script's editor has a Project Settings → Script Properties screen where values can be added or edited by hand. If the PIN was typed there as plain text, login will always fail — the app compares against a SHA-256 *hash*, not the raw PIN. Fix: delete that property and run `setPin('yourpin')` properly instead.

**3. Quick self-check, no website needed.** Run this directly in the same project, with a candidate PIN:
```js
function check(){ testPin('1212'); }
```
Run it and read the log — it tells you `true`/`false` against what's actually stored, bypassing the website and network entirely. If it says `true` but the website still rejects it, that points back to cause #1 (wrong project/URL).

Stray spaces from a mobile keyboard are no longer a concern — the PIN is trimmed automatically on both the page and the server before comparing.
