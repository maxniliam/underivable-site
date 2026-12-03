# underivable site

Static site, no build step. GitHub Pages serves it from the root of `main`.

| File | Purpose |
|---|---|
| `index.html` | Home page |
| `notes/` | Notes, one HTML file each |
| `404.html` | Page for missing addresses |
| `mark.svg` | Mark and favicon |
| `og.png` | Preview image for links (1200 x 630) |
| `robots.txt`, `sitemap.xml` | For search engines |
| `.nojekyll` | Serve files as they are, without Jekyll |

## Site address

All absolute links use `https://maxniliam.github.io/underivable-site/`. They sit in `robots.txt`, `sitemap.xml` and the `canonical` and `og:` tags in each page. When a custom domain is set, add a `CNAME` file with the domain and replace that address everywhere:

```bash
grep -rl "maxniliam.github.io/underivable-site" . | xargs sed -i "s#https://maxniliam.github.io/underivable-site#https://NEW-DOMAIN#g"
```

## Adding a note

Copy `notes/right-about-the-value.html`, change text, title, description and `canonical`, add a row to the Notes list in `index.html` and a `<url>` to `sitemap.xml`.

## Before going live

- Real email address in the Contact section of `index.html`
- Self-host the Inter font instead of loading it from Google
- A lawyer reads the footer text
