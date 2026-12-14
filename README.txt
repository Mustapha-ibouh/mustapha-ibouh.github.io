Mustapha Ibouh - personal academic website
==========================================

A single-page static site. Plain HTML and CSS, no framework, no build step,
no external fonts, no analytics, no tracking. Every asset is local and
referenced with a relative path, so the folder can be uploaded as is to any
static host (GitHub Pages, Netlify, OVH, a university server, ...).

Files
-----
index.html                  the page (all content)
style.css                   the styling
favicon.svg                 browser tab icon (the MI monogram)
photo.jpg                   portrait used in the hero (560x560, square crop)
IBOUH_Mustapha_CV_EN.pdf    CV, English (the "Download CV" button)
IBOUH_Mustapha_CV_FR.pdf    CV, French
README.txt                  this note

To edit
-------
Open index.html in any text editor. Sections are marked <section id="...">;
the nav links at the top point to those ids. Colours and type sizes are the
variables at the top of style.css.

The small MI monogram beside the name in the header is inline SVG in
index.html (inside <a class="brand">), so it needs no image file; favicon.svg
holds the same drawing on a teal tile for the browser tab.

To publish (example: GitHub Pages)
----------------------------------
1. Create a repository named <username>.github.io.
2. Upload the six site files (index.html, style.css, favicon.svg, photo.jpg and
   the two PDFs) to the root of that repository.
3. In the repository settings, enable Pages for the main branch, root folder.
4. The site appears at https://<username>.github.io/ after a minute or two.

To preview locally, open index.html in a browser.
