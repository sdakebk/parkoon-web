# parkoon-web

Static site for Parkoon, served by GitHub Pages at https://parkoon.deltarama.com.

| URL | File | Used for |
| --- | --- | --- |
| `/` | `index.html` | Home |
| `/privacy` | `privacy.html` | App Store Connect Privacy Policy URL |
| `/terms` | `terms.html` | Terms of Use (in-app and optional App Store link) |
| `/credits` | `credits.html` | Data attribution |
| `/support` | `support.html` | App Store Connect Support URL |

GitHub Pages serves `/privacy` from `privacy.html`, so the extensionless URLs work without extra config. `CNAME` sets the custom domain; DNS at Porkbun has a CNAME record for `parkoon` pointing to `sdakebk.github.io`.

Keep these pages in step with the app's bundled copies in `sdakebk/asp` (`App/Resources/Legal/*.json` and `docs/legal/*.html`). No analytics or scripts, so the App Store privacy answer "Data Not Collected" stays true.

## Brand

Styling follows the iOS app: colors are the app's design tokens (`sdakebk/asp` `tools/design-system/generated/tokens.css`, dark canvas `#0A0B0D`, accent mint `#4DFF7C`) and the brand mint `#3ACF8F`. The app icon is the raccoon mascot on deep green `#012321`, and the launch splash is dark gray `#1A1C1F`. The raccoon mark (`assets/parkoon-mark.png`) and icons come from `App/Assets.xcassets` and the Parkoon Figma file ("branding · refined" section). Text uses the system font (SF Pro on Apple devices, same as the app) with Inter as the web fallback; Inter is self-hosted under the SIL Open Font License (`assets/fonts/Inter-OFL.txt`).
