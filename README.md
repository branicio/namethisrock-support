# Name This Rock support site

Static pages for Name This Rock on iPhone (iOS 17+) and Android (Android 12+). The site uses plain HTML, a shared stylesheet, and two optimized copies of original app artwork. No build step or external libraries are required.

| Page | Intended URL |
| --- | --- |
| Home | https://branicio.github.io/namethisrock-support/ |
| Support | https://branicio.github.io/namethisrock-support/support/ |
| Privacy Policy | https://branicio.github.io/namethisrock-support/privacy/ |
| Terms of Use | https://branicio.github.io/namethisrock-support/terms/ |
| Impressum | https://branicio.github.io/namethisrock-support/impressum/ |

Legacy `/android/`, `/android/support/`, `/android/privacy/`, and `/android/terms/` paths redirect immediately to the single unified pages above while preserving URL fragments, so existing links in Google Play and earlier Android builds continue working without broken links.

Keep the developer’s legal name (`Paulo Branicio`) on `impressum/index.html` only. Footers across all pages use `© 2026 Name This Rock`, and provider/controller references in Privacy and Terms link to the Impressum.

Serve this directory as the root of the GitHub Pages project. All navigation and artwork references are relative, so the same pages work in a local preview and below the published project path. The support address is `braniapps@gmail.com`. Plan terms appear on the home, support and terms pages. Keep those descriptions aligned with the apps, App Store and Google Play configurations.

`app-icon.png` derives from the app icon. `assets/geode.jpg` derives from the original geode illustration in the app.
