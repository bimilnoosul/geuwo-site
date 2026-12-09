# GeuWo site (draft)

Static pages for GeuWo: the home page, the privacy policy (`/privacy/`) and the page that tells people how to delete their GeuWo account (`/delete-account/`, the web resource Google Play asks for).

- Plain HTML and one stylesheet, no build step. Open `index.html` in a browser to preview.
- Links are relative, so the site works the same under `github.io/geuwo-site/` and under a domain of its own.
- Colors and the Urbanist font come from the GeuWo design system.
- It is a **draft**: each page shows a draft banner. Remove the banner line in each page before the Google verification request.
- Before each release, re-check the policy against the apps (for example that there is still no analytics or crash reporting).
