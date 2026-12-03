# underivable site

Static site, no build step. GitHub Pages serves it from the root of `main`.

| File | Purpose |
|---|---|
| `index.html` | Home page |
| `notes/<slug>/index.html` | Notes, one folder per note (clean URLs without `.html`) |
| `notes/index.html` | Redirects `/notes/` to `/#notes` |
| `404.html` | Page for missing addresses |
| `CNAME` | Custom domain (`underivable.com`) for GitHub Pages |
| `mark.svg` | Mark and favicon |
| `og.png` | Preview image for links (1200 x 630) |
| `robots.txt`, `sitemap.xml` | For search engines |
| `.nojekyll` | Serve files as they are, without Jekyll |

## Site address

All absolute links use `https://underivable.com/` (configured via `CNAME`). They sit in `robots.txt`, `sitemap.xml` and the `canonical` and `og:` tags in each page.

## Adding a note

Copy `notes/right-about-the-value/` to `notes/<new-slug>/`, edit `index.html` (text, title, description, `canonical` and `og:url` ending with `/`), add a row to the Notes list in `index.html` pointing to `notes/<new-slug>/`, and add a `<url>` to `sitemap.xml`.

## Before going live

- Real email address in the Contact section of `index.html`
- Self-host the Inter font instead of loading it from Google
- A lawyer reads the footer text
