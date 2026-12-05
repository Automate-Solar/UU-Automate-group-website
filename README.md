# Research Hub — GitHub Pages starter

A small, Markdown-first portal for a research group. It is intended to collect links to experiment-control interfaces, software, tutorials, protocols and other frequently used resources in one place.

## What is included

- `index.md` — the main portal dashboard. Edit this file to add, remove or rename resource links.
- `tutorials/` — tutorial index and a copyable Markdown template.
- `protocols/` — experimental protocol index.
- `software/` — software and analysis directory.
- `_layouts/default.html` and `assets/css/style.scss` — shared layout and minimal styling.
- `.github/workflows/pages.yml` — automatic GitHub Pages deployment.

There is no database, backend, JavaScript framework or paid hosting requirement.

## Publish on GitHub Pages

1. Create a GitHub repository. For example, `research-hub`.
2. Upload the contents of this folder to the repository's `main` branch.
3. Edit `_config.yml`:
   - Set `url` to `https://YOUR-USERNAME.github.io`.
   - Set `baseurl` to `/research-hub` if the repository is named `research-hub`.
   - If the repository is named `YOUR-USERNAME.github.io`, set `baseurl` to an empty string: `baseurl: ""`.
4. Open **Settings → Pages** and set **Source** to **GitHub Actions**.
5. The workflow deploys on every push to `main`. After the first successful run, the project site will be at `https://YOUR-USERNAME.github.io/research-hub/` (or the user-site URL if using the special repository name).

## Add or edit resources

### Homepage links

Edit `index.md`. For cards that should open a resource, change the relevant `<div class="resource-card">` into an anchor (`<a class="resource-card" href="https://...">`) and close it with `</a>`. Use the full URL, for example:

```html
<a class="resource-card" href="https://example.org"> ... </a>
```

Remove any card or list item that your group does not need. The starter intentionally leaves unconfigured links as non-clickable cards or plain text.

### Add a tutorial

1. Copy `tutorials/template.md` to a new file, for example `tutorials/hyperspectral-camera.md`.
2. Change its `title`, `description` and `permalink` in the front matter. The permalink should match the filename, e.g. `/tutorials/hyperspectral-camera/`.
3. Write the tutorial in Markdown.
4. Add a link to it in `tutorials/index.md`.

### Add a protocol or software resource

Edit `protocols/index.md` or `software/index.md`, or create a dedicated Markdown page in the corresponding folder and link to it.

## Important: internal links and security

GitHub Pages publishes a **public website**. Do not put passwords, API tokens, private access details or confidential information in this repository.

It is fine to list a laboratory-only URL if your institution's network or VPN already protects access to the underlying service. However, a public GitHub Pages website does not make a local network address reachable from outside the university network. Use the actual approved hostname or URL for your environment, and verify that access controls are in place.

For shared documents, prefer stable university-approved links with appropriate permissions. Do not upload sensitive laboratory records or unpublished data unless explicitly approved.

## Local preview (optional)

If Ruby and Bundler are installed:

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://127.0.0.1:4000/research-hub/` in your browser. If you use a user-site repository with an empty `baseurl`, open `http://127.0.0.1:4000/`.
