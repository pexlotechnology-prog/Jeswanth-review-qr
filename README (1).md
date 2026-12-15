# Jeswanth Men's Fashion – Google Review Assistant

Static site (HTML/CSS/vanilla JS). No backend, database, analytics, external fonts or APIs. Review text is generated locally.

## Files
- `index.html` – the whole app
- `sw.js` – offline cache (network-first, so updates still arrive)
- `manifest.webmanifest` – lets Android offer "Add to Home screen"
- `logo.png` – **add your existing logo here** (square works best). If missing, a gold "J" is shown.

## Deploy on GitHub Pages
1. Put these files in the root of your existing repo (replace the old `index.html`; filename must be lowercase).
2. Commit and push to `main`.
3. Repo → Settings → Pages → Source: "Deploy from a branch", Branch `main`, folder `/ (root)` → Save.
4. Wait ~1 minute, open `https://<username>.github.io/<repo>/`.
5. Visit it once online; afterwards it loads offline.
6. Make the QR code: paste that URL into any free QR generator (e.g. your phone's Google Lens/Chrome "Create QR code" share option), download the image and print it. The app does not generate QR codes itself.

## What automatic pasting can and cannot do
| Approach | Verdict |
|---|---|
| Clipboard API (`writeText`) | **Works.** Needs HTTPS (GitHub Pages is) and a tap. This is what the app uses. |
| Pasting into Google's review box | **Not possible from a web page.** Browsers block scripts from touching another site (google.com), and reading/pasting across sites is deliberately forbidden. |
| Web Share API | Opens Android's share sheet for text. Google Maps/Reviews is not a share target that fills the review box, so it adds a step instead of removing one. Not used. |
| URL parameters / deep links | The `g.page/r/…/review` link opens the review screen (usually in Google Maps), but Google offers no parameter for pre-filled review text. |
| Browser extension | Android Chrome doesn't support extensions, and customers won't install one. Injecting text into Google's page would also be the kind of hidden script you asked to avoid. |
| Android accessibility automation | Needs a native app with accessibility permission that controls another app's screen. Google Play restricts this, it is fragile, and it is not "a QR code and a web page". Not recommended. |

**Result:** one tap on "Use This Review" copies the text, shows the instruction "Tap the review box, paste your review, and submit.", and opens the Google review link after 3 seconds (the "Open Google Reviews" button is always there if a popup blocker interferes). The customer pastes and presses submit themselves. Nothing is auto-submitted.

## Honesty and Google policy notes
- Drafts use only the options and text the customer entered. Neutral and negative options exist, and any selected complaint is always kept when a shorter draft uses only some selections.
- Don't offer discounts or rewards for reviews, and don't steer unhappy customers away from the Google link; Google's policies prohibit both.
- Tamil covers the interface; categories, options and drafts are English.

## Testing checklist (do on a real Android phone, Chrome)
- [ ] Page loads from the QR code; logo (or "J") shows; no horizontal scrolling at 360px width
- [ ] EN / தமிழ் toggle changes labels
- [ ] Open/close several categories; tap chips; the count badge and top progress bar update
- [ ] Tap "Create review drafts" with nothing selected → message appears
- [ ] Select a few options (include one negative) → up to 10 drafts, varied lengths; negative option appears in every draft
- [ ] Each Length option (Mixed/Short/Medium/Long) changes results; Regenerate gives new drafts
- [ ] Edit a draft; the character counter updates
- [ ] "Use This Review" → "Copied" appears, text preview shows, countdown, Google review page opens
- [ ] Paste in Google's review box: your edited text appears
- [ ] "Copy again" and "Close" work
- [ ] "Clear all" resets everything
- [ ] Airplane mode after one online visit: page still opens and generates drafts (the Google link needs internet)
- [ ] Reload: nothing was remembered (nothing is stored)
