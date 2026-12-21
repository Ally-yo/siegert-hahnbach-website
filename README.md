# Siegert Hahnbach Static Website

Production-ready static website for GitHub Pages and Cloudflare.

## Structure

- `index.html` - homepage
- `impressum.html` - Impressum (legal notice)
- `datenschutz.html` - Datenschutzerklärung (privacy policy)
- `404.html` - GitHub Pages fallback
- `css/style.css` - all visual styling
- `js/script.js` - carousel, smooth scrolling, menu tabs and mobile navigation
- `assets/images` - local optimized images
- `assets/fonts` - local Playfair Display and Raleway font files
- `assets/icons` - favicon and touch icon

## Deployment

The site is served by GitHub Pages from the `main` branch of this repository. Every push to `main` is published automatically within about a minute. No build step, backend, database, framework or package install is required.

## Cloudflare

The domain's DNS points to GitHub Pages. The site sets no cookies and uses no analytics or tracking (no Google Analytics, no Cloudflare Web Analytics). If an analytics tool is ever enabled, update section 3 of `datenschutz.html` first.

## Maintenance

Replace images in `assets/images` with the same file names to update the slideshow, cards and section photos. Edit visible text directly in the HTML files. Opening hours, contact details and event dates appear in `index.html`; structured data appears in the JSON-LD block in the document head.

## Legal Pages

`impressum.html` and `datenschutz.html` contain the final legal texts (standard wording). Keep them in sync with the business details, hosting setup and any tools added to the site.
