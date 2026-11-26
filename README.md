# UX90 Creations

UX90 Creations is a digital consultancy for new businesses. We build websites that can be found on Google, set up Google Business Profiles and run marketing campaigns.

## Site structure

- `index.html` introduces the three launch services and the Launch Package and includes the contact form.
- `services/` contains the three service pages and the Local SEO page for businesses with an existing site. Retired service URLs are kept as redirect stubs.
- `about.html`, `case-studies.html` and `privacy-policy.html` cover the consultancy, success stories and website privacy.

The site uses plain HTML, CSS and JavaScript. Put paired `data-en` and `data-es` attributes on leaf elements only. Initial text must match `data-en` exactly. Wrap text next to an icon or another child element in its own translated span. `switchLanguage` in `scripts/main.js` replaces each translated element’s text content.

## Local preview

After editing any English page, run `python tools/build_es.py` and commit the regenerated `es/` folder. Spanish copy lives in `data-es` / `data-es-*` attributes on the English pages. The generator also updates the language alternates and `sitemap.xml`.

Run from the repository root:

```sh
python -m http.server 8000
```

Open http://localhost:8000.

## Deployment

GitHub Pages serves the `main` branch with no build step. `CNAME` sets the custom domain to `ux90.dev`.

Contact UX90 Creations at machindavid2@gmail.com or +1 (786) 992-6153.
