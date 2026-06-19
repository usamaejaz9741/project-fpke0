# Challan-e-Mohabbat

A tiny, dependency-free static site for a playful “Official Love Court Settlement Portal.”

## What is included

- `index.html` — the complete app, including CSS and JavaScript.
- `.nojekyll` — lets GitHub Pages serve the site without Jekyll processing.
- `robots.txt` — keeps the deployment tidy for static hosts.
- `netlify.toml` — optional Netlify config for basic security headers.
- `vercel.json` — optional Vercel config for basic security headers.

## Local preview

Open `index.html` directly in a browser, or run a quick local server from this folder:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy options

### Netlify

Drag this folder, or the ZIP file, into Netlify Drop. Netlify will use `netlify.toml` automatically.

### Vercel

Import the folder as a static project. No build command is needed. Vercel will use `vercel.json` automatically.

### GitHub Pages

Push this folder to a repository and enable GitHub Pages from the repository settings. The `.nojekyll` file is already included.

## Customization

Edit the visible text in `index.html`:

- Page title: `<h1 id="page-title">Am I forgiven? 🥺</h1>`
- Subtitle: `<p class="subtitle">...</p>`
- Approval message: `<div id="message">...</div>`
- Button labels: the `#yes` and `#no` buttons

## Notes

The page uses only native HTML, CSS, and JavaScript. There are no external assets, dependencies, trackers, or build steps.
