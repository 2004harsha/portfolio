# Harsha M Purohit — Portfolio

Personal portfolio site: a single static `index.html` with no build step or dependencies.

## Structure

```
index.html          # entire site (HTML, CSS, JS inline)
resume.pdf          # linked from the header icons
images/             # project card background images
netlify.toml        # Netlify config (publish dir + security/cache headers)
```

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to Netlify

**Option A — Git (recommended):** In Netlify, choose *Add new site → Import an existing project*, pick
`2004harsha/portfolio`, leave build command empty, and set publish directory to `.`. Every push to
`main` redeploys automatically.

**Option B — Drag and drop:** Drag this folder onto Netlify Drop. `netlify.toml` is picked up automatically.

## Notes

- The intro animation is skipped for visitors with *Reduce Motion* enabled; add `?intro` to the URL to force it.
- Fonts load from Google Fonts; everything else is self-contained.
