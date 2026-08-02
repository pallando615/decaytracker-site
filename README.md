# decaytracker-site

Public pages for the **Decay Tracker** iOS app: the privacy policy and terms of
service that the App Store listing and the in-app Settings screen link to.

This repository is public so that these pages are reachable without a login —
App Review fetches the privacy policy anonymously, so it cannot live behind
authentication. The app's source code is in a separate, private repository.

## Contents

| File | Published at |
|---|---|
| `index.html` | `/` |
| `privacy.html` | `/privacy.html` |
| `terms.html` | `/terms.html` |
| `style.css` | shared styling, light and dark |

Plain static HTML, no build step. `.nojekyll` disables Jekyll processing so the
files are served exactly as written.

## Publishing

Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/`.

## Before submitting to the App Store

- [ ] Add a governing-law clause to `terms.html` once the jurisdiction is
      confirmed. It is deliberately omitted rather than guessed.
- [ ] Decide whether to publish a direct contact address. Both pages currently
      route enquiries to the App Store listing's support channel, which is valid
      but indirect.
- [ ] Have the terms reviewed by someone qualified. They were drafted as a
      starting point, not as legal advice — the safety disclaimer in particular
      matters for an app that comments on brake pads and protective equipment.
