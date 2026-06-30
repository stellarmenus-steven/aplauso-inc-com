# Aplauso Inc. — Website

A single-page static marketing site for Aplauso Inc., built with plain HTML and CSS (no build step). Designed to be deployed on **DigitalOcean App Platform** as a static site.

## Structure

```
.
├── index.html          # Home: header, Who We Are, Our Brands, Get in Touch, footer
├── privacy.html        # Privacy Policy
├── terms.html          # Terms of Use (governed by Massachusetts law)
├── 404.html            # Not-found page
├── css/
│   └── styles.css      # All styles + brand color scheme
├── assets/
│   ├── aplauso-logo.png        # Full logo (header)
│   ├── aplauso-icon.png        # Icon / favicon
│   └── companies/              # Logos for the brands we operate
└── .do/
    └── app.yaml        # DigitalOcean App Platform spec
```

## Local preview

From the project root:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy to DigitalOcean App Platform

1. Push this repo to GitHub.
2. In `.do/app.yaml`, update the `github.repo` field to your `owner/name` and confirm the branch.
3. In the DigitalOcean control panel: **Create → Apps → GitHub**, pick the repo, and App Platform will detect it as a static site. Or use the CLI:

   ```bash
   doctl apps create --spec .do/app.yaml
   ```

There is no build command. App Platform serves the files directly from the repo root
(`index_document: index.html`, `error_document: 404.html`).

### Custom domain

`aplausoinc.com` (with `www` as an alias) is configured in `.do/app.yaml`. After the
first deploy, point your domain's DNS to DigitalOcean (or add the domain in the App
Platform settings) to issue the automatic Let's Encrypt certificate.

## Editing content

- **Brands:** edit the `.brand-card` blocks in `index.html`.
- **Contact / address:** the "Get in Touch" section in `index.html` and the address blocks in the legal pages.
- **Colors:** CSS custom properties at the top of `css/styles.css` (`:root`).

## Contact

- General: hello@aplausoinc.com
- Legal: legal@aplausoinc.com
