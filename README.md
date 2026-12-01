# apps.evitaly.me

Static legal and support pages for my iOS apps, served by GitHub Pages at https://apps.evitaly.me.

| Route | Purpose |
|---|---|
| `/` | List of apps |
| `/<app>/` | App landing page |
| `/<app>/privacy/` | Privacy policy (App Store Connect "Privacy Policy URL") |
| `/<app>/support/` | Support page (App Store Connect "Support URL") |
| `/glucaly/logbooks/` | Glucaly printable logbook PDFs (built by `store/logbooks/make_pdfs.sh` in the app repo) |

Add an app by copying `howmuch/` to a new folder and linking it from `index.html`.
