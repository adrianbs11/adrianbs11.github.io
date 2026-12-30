# Adrian Barquero-Sanchez: academic website

A single-page static site. No build step, no dependencies: everything is in `index.html`.

## Publish it for free on GitHub Pages

1. Create a GitHub account if you do not have one. Your username becomes part of the address.
2. Create a new **public** repository named exactly `USERNAME.github.io` (replace `USERNAME` with your GitHub username).
3. On the repository page choose **Add file → Upload files**, drag in `index.html`, `.nojekyll`, `README.md` and the `assets` folder, then **Commit changes**.
4. Open **Settings → Pages**. Under *Build and deployment*, set *Source* to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
5. After a minute or two the site is live at `https://USERNAME.github.io`.

Any later change you commit is published automatically.

## Editing

Open `index.html` in any text editor (or click the pencil icon on GitHub). Each section is marked with a comment banner.

- **Photo**: `assets/photo.jpg` (600 × 800 px, portrait). Replace the file to change it.
- **New paper**: copy one `<li class="pub">` block to the top of the list in the Publications section. Set `data-kind` to `journal` or `preprint` and update the count in the note under the heading.
- **New student or ancestor**: in the Genealogy section, copy a `leaf` block (student) or a `node` plus `stem` pair (ancestor).
- **New event**: copy one `<li>` block to the top of the list in the Activities section.
- **Colors and fonts**: the `:root` block at the top of the file holds all of them.

## Optional

- **Custom domain**: Settings → Pages → Custom domain.
- **CV**: put `cv.pdf` in `assets/` and add `<li><a href="assets/cv.pdf">CV</a></li>` to the list of links under your name.
