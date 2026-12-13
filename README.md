# EPIQ – Earthquake Physics & Integrated Quantification

A plain HTML/CSS static website, rebuilt from the Google Sites version, ready for GitHub Pages. No build tools needed.

## Files
- `index.html` – About (home) page
- `teaching.html` – Teaching page
- `css/style.css` – all styling (change colours at the top under `:root`)
- `images/` – your pictures (see `images/README.txt` for the six file names)
- `.nojekyll` – tells GitHub Pages to serve the files as-is

## Publish on GitHub Pages
1. Sign in at https://github.com and click **New repository**.
   - For a site at `https://<username>.github.io`, name it `<username>.github.io`.
   - Any other name gives `https://<username>.github.io/<repo-name>/`.
2. Make it **Public**, then click **Create repository**.
3. Click **uploading an existing file**, drag in everything from this folder (keep the `css` folder), and click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and **Save**.
5. Wait 1–2 minutes; the address appears at the top of the Pages settings.

## Edit later
Edit any `.html` file on GitHub (pencil icon) and commit; the site updates in about a minute.
To add a page: copy `teaching.html`, rename it, change its content, and add a link to it in the `<nav>` of every page.

## Custom domain (optional)
In **Settings → Pages → Custom domain**, enter your domain and follow GitHub's DNS instructions.

## Preview locally
Double-click `index.html`, or run `python3 -m http.server` in this folder and open http://localhost:8000.
