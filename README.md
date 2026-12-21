# Name This Rock support site

Static pages for Name This Rock on iPhone (iOS 17+) and Android (Android 12+). The site uses plain HTML, a shared stylesheet, and two optimized copies of original app artwork. No external libraries are required.

| Page | Intended URL |
| --- | --- |
| Home | https://branicio.github.io/namethisrock-support/ |
| Support | https://branicio.github.io/namethisrock-support/support/ |
| Privacy Policy | https://branicio.github.io/namethisrock-support/privacy/ |
| Terms of Use | https://branicio.github.io/namethisrock-support/terms/ |
| Impressum | https://branicio.github.io/namethisrock-support/impressum/ |

The home, support, privacy and terms pages also exist in German (`de/`), Greek (`el/`), Spanish (`es/`), French (`fr/`), Italian (`it/`), Polish (`pl/`) and Brazilian Portuguese (`pt-br/`), for example https://branicio.github.io/namethisrock-support/de/support/. The apps open the page in the language on screen, so keep these paths. The Impressum exists once, in English.

Edit only the English pages and `site.css` here. The translated pages and the language links on every page are generated from them in the private app repository, where `python3 tools/site.py build` writes them and `python3 tools/site.py check` reports a page that is out of date. The English privacy policy and terms prevail if a translation differs.

Legacy `/android/`, `/android/support/`, `/android/privacy/`, and `/android/terms/` paths redirect immediately to the single unified pages above while preserving URL fragments, so existing links in Google Play and earlier Android builds continue working without broken links.

Keep the developer’s legal name (`Paulo Branicio`) on `impressum/index.html` only. Footers across all pages use `© 2026 Name This Rock`, and provider/controller references in Privacy and Terms link to the Impressum.

Serve this directory as the root of the GitHub Pages project. All navigation and artwork references are relative, so the same pages work in a local preview and below the published project path. The support address is `braniapps@gmail.com`. Plan terms appear on the home, support and terms pages. Keep those descriptions aligned with the apps, App Store and Google Play configurations.

`app-icon.png` derives from the app icon. `assets/geode.jpg` derives from the original geode illustration in the app.
