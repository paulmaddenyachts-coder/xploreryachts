# Xplorer Yachts — Website

Static single-page site for **xploreryachts.com**. The owner's-representation
practice of Paul M. Madden — vessel acquisition, commercial-to-yacht conversion,
and new build oversight.

## Stack

- Pure HTML/CSS/vanilla JS (no build step)
- Hosted on Netlify
- Form submissions handled by Netlify Forms

## Local preview

Just open `index.html` in any browser. No build, no server required.

```bash
open index.html
```

## Deploy

The site auto-deploys on `git push` to `main`. Netlify config in `netlify.toml`.

## Files

| Path | Purpose |
|---|---|
| `index.html` | Single-page site, all sections |
| `thank-you.html` | Post-form-submit landing page |
| `sitemap.xml` | Search-engine sitemap |
| `robots.txt` | Crawler rules |
| `netlify.toml` | Build & header config |
| `assets/` | Hero, project, and logo imagery |

## Editing copy

Open `index.html` in any text editor. Each section is clearly commented
(`<!-- ============ SECTION NAME ============ -->`). Find, edit, save.

## Adding a project to the Vessels section

Find the `<!-- ============ PROJECTS ============ -->` section and copy one of
the existing `<article class="project">` blocks. Swap the image, tag, title,
meta line, and description.

## Form submissions

Form submissions arrive in the Netlify dashboard under **Forms → inquiry**.
Set up an email notification in: Site settings → Forms → Notifications.

---

© Paul M. Madden · Xplorer Yachts · Newport, RI
