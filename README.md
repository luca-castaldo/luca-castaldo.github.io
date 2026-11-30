# Luca Castaldo: personal website

Plain HTML and CSS, published with GitHub Pages. There is no build step: what is in this repository is the site.

## Files

- `index.html`: all the content (about, publications, CV). This is the file to edit when something changes.
- `style.css`: the design (fonts, colours, layout).
- `fonts/`: self-hosted web fonts, Latin Modern Roman 17 and TeX Gyre Pagella (GUST Font License, see `fonts/GUST-FONT-LICENSE.txt`).
- `favicon.svg`: the browser-tab icon.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

## Adding a paper

In `index.html`, find the Publications list, copy one `<li> … </li>` block, paste it in the right place (newest first) and edit the title, details and link. Commit the change; the live site updates within a minute or two.
