# Vaishnevan Thayaseelan: portfolio

My engineering portfolio. It's a plain static site: one HTML page, a favicon and an `img/` folder. There's no build step and nothing to install.

Live at: `https://<your-github-username>.github.io/` (once it's set up, see below)

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole site: text, layout (CSS) and the gallery and lightbox script, all in one file |
| `img/` | Every CAD render, drawing and photo the page shows |
| `favicon.svg` | The little "VT" icon in the browser tab |
| `.nojekyll` | An empty file that tells GitHub to serve the files as they are, without running its Jekyll processing |
| `README.md` | This file. Visitors to the site don't see it |

## Putting it online with GitHub Pages (about 10 minutes)

1. **Make a GitHub account** at github.com if you don't have one. Your username becomes part of the URL, so pick something clean, like `vthayaseelan`.
2. **Create a new repository.** Click **+** (top right), then **New repository**.
   - Name it exactly **`<your-username>.github.io`**, for example `vthayaseelan.github.io`. That special name gives you the short URL `https://vthayaseelan.github.io`.
   - Set it to **Public**. Free GitHub Pages only works on public repositories.
   - Don't tick "Add a README". This folder already has one.
3. **Upload the files.** On the new repository's page, click **uploading an existing file**. Unzip `portfolio.zip` on your computer, open the `portfolio` folder, select **everything inside it** (including the `img` folder), and drag it all into the browser. Click **Commit changes**.
   - The `.nojekyll` file is hidden on Mac and Windows. If it doesn't upload, the site still works, so don't worry about it.
   - Make sure `index.html` ends up at the top level of the repository, not inside a `portfolio/` subfolder.
4. **Turn on Pages.** In the repository, go to **Settings → Pages**. Under "Build and deployment", set **Source** to **Deploy from a branch**, pick the branch **main** and the folder **/ (root)**, then click **Save**.
5. **Wait a minute or two,** then open `https://<your-username>.github.io`. Your site is live. Put that link on your resume and LinkedIn.

## Updating it later

- **Text:** open `index.html` on GitHub, click the pencil icon, edit, then **Commit changes**. The site updates within a minute or two.
- **New image:** upload it into `img/` (Add file → Upload files), then reference it in `index.html` as `img/your-file.jpg`.
- Keep images under about 300 KB each (export JPGs at around 1400 px wide) so the page loads fast on phones.

## Optional: a custom domain

If you buy a domain (for example `vaishthayaseelan.com`, usually about $15 a year), add it under **Settings → Pages → Custom domain** and follow GitHub's DNS instructions. Everything else stays the same.
