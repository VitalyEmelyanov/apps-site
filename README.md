# apps.evitaly.me

Static legal and support pages for my iOS apps, served by GitHub Pages at https://apps.evitaly.me.

| Route | Purpose |
|---|---|
| `/` | List of apps |
| `/<app>/` | App landing page |
| `/<app>/privacy/` | Privacy policy (App Store Connect "Privacy Policy URL") |
| `/<app>/support/` | Support page (App Store Connect "Support URL") |
| `/glucaly/logbooks/` | Glucaly printable logbook PDFs (built by `store/logbooks/make_pdfs.sh` in the app repo) |

Arterly's pages are a copy of its own site (`arterly-site` repo, https://arterly.app), which stays the primary one used in App Store Connect and the app. When a page changes there, copy it here again and keep the links under `/arterly/`.

Add an app by copying `howmuch/` to a new folder and linking it from `index.html`.
