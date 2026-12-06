# drevix.dev

Static legal and support pages for Drevix Labs iOS apps, served by GitHub Pages at https://drevix.dev.

| Route | Purpose |
|---|---|
| `/` | HowMuch landing page (`index.html` + `landing.css`, media in `howmuch/media/`). While HowMuch is the only listed app the home page is its landing; Arterly and Glucaly pages stay reachable by direct link |
| `/howmuch/` | Forwards to `/` (App Store Connect Marketing URL) |
| `/<app>/` | App landing page (`style.css`) |
| `/<app>/privacy/` | Privacy policy (App Store Connect "Privacy Policy URL") |
| `/<app>/support/` | Support page (App Store Connect "Support URL") |
| `/glucaly/logbooks/` | Glucaly printable logbook PDFs (built by `store/logbooks/make_pdfs.sh` in the app repo) |
| `/t` | Redirect to the HowMuch App Store campaign link `ct=tiktok_bio` (TikTok bio), from `t.html` |

The App Store buttons on `/` and `/howmuch/` use the campaign link `ct=website`.

Arterly's pages are a copy of its own site (`arterly-site` repo, https://arterly.app), which stays the primary one used in App Store Connect and the app. When a page changes there, copy it here again and keep the links under `/arterly/`.

To list several apps again, move the landing to `/howmuch/` and turn `/` back into an app list. Add an app by copying `glucaly/` to a new folder.
