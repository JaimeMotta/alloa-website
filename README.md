# ALLÖA website

Static landing page and prototype privacy policy. No build step, cookies,
analytics, external fonts, or third-party JavaScript are used.

The production brand icon is included as `alloa-app-icon-512.png` for social
previews and touch bookmarks. Source sizes for Strava and iOS live in the parent
project under `design/app-icon/`.

## Preview locally

From this directory, run a static HTTP server and open `index.html` through it.

## Publish

Upload the complete `website` directory to any static host. Both `index.html`
and `privacy.html` must remain at the site root alongside `styles.css` and
`favicon.svg`.

For Strava registration, use the published GitHub Pages origin as the Website
value and `jaimemotta.github.io` as the Authorization Callback Domain. Strava
must receive the exact HTTPS callback below; the callback page then returns to
the installed iOS app through its custom URL scheme.

### GitHub Pages

Create a public repository named `alloa-website`, push this directory to its
`main` branch, then configure Pages to deploy from `main` at the repository root.
The `.nojekyll` file keeps publication strictly static.

Published site: `https://jaimemotta.github.io/alloa-website/`

For Strava registration use:

- Website: `https://jaimemotta.github.io/alloa-website/`
- Authorization Callback Domain: `jaimemotta.github.io`
- Strava redirect URI:
  `https://jaimemotta.github.io/alloa-website/strava-callback/`
- The callback page forwards the untouched OAuth parameters to
  `alloa://strava-callback` so `ASWebAuthenticationSession` can return to iOS.
