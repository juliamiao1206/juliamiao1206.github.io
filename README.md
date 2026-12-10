# Chloe Chan — personal website

Static site ready for GitHub Pages. Minimal CV template, built from the supplied CV.

## Files to upload

- `index.html` — the whole site content (required entry file)
- `styles.css` — layout and styling
- `README.md` — this note (optional, safe to upload)

Keep `index.html` at the **top level** of the repository. Drag the files themselves into GitHub, not the enclosing `chloe-chan-site` folder.

## Deploy by dragging files into GitHub

1. **Create the repository.** On GitHub, click **+ → New repository**.
   - For a site at `https://<your-username>.github.io/`, name the repo exactly `<your-username>.github.io`.
   - For a project site at `https://<your-username>.github.io/<repo-name>/`, use any repo name, e.g. `chloe-chan`.
   - Choose **Public** (required for Pages on a free account) and click **Create repository**.

2. **Upload the files.** On the repository's **Code** tab, click **Add file → Upload files**. Drag `index.html`, `styles.css` and `README.md` from this folder into the browser window.
   - Add a commit message such as `Add personal website`.
   - Choose **Commit directly to the main branch** and click **Commit changes**.

3. **Turn on Pages.** Go to **Settings → Pages** (under "Code and automation"). Under **Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)`
   - Click **Save**.

4. **Visit the site.** After a few minutes (up to about 10), open:
   - User site: `https://<your-username>.github.io/`
   - Project site: `https://<your-username>.github.io/chloe-chan/`

## Before you publish

- The CV's phone number and email address will be **public** on the internet. Remove or replace them in `index.html` if you do not want them published.
- Every later edit means re-uploading the changed file in GitHub (or editing it in the browser) and committing again.
- Web upload limits: up to 100 files at a time, 25 MiB per file. This site is far below that.
- The LinkedIn link in the CV is a demo URL — update it in `index.html` before sharing the site.

## Changing the design

This is the Minimal CV direction from the four templates shown earlier. To use a different one, ask for a redesign and replace `index.html` and `styles.css` — the deployment steps stay the same.
