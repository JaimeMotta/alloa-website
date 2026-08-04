# ALLÖA website

Static landing page and prototype privacy policy. No build step, cookies,
analytics, external fonts, or third-party JavaScript are used.

## Preview locally

From this directory, run a static HTTP server and open `index.html` through it.

## Publish

Upload the complete `website` directory to any static host. Both `index.html`
and `privacy.html` must remain at the site root alongside `styles.css` and
`favicon.svg`.

For Strava development registration, use the resulting public origin as the
Website value. The OAuth callback remains separate: use `localhost` as the
Authorization Callback Domain and `alloa://localhost/strava-callback` as the
iOS redirect URI until a production domain is available.

### GitHub Pages

Create a public repository named `alloa-website`, push this directory to its
`main` branch, then configure Pages to deploy from `main` at the repository root.
The `.nojekyll` file keeps publication strictly static.
