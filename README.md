# Turya Chaudhuri — Portfolio

Product design, painting and photography by Turya Chaudhuri, Product Design at Parsons School of Design, New York.

The whole site is one page, `index.html`, with pictures in `img/` and the portrait in `portrait.jpg`.
Each menu item is its own page through the address hash (`#projects`, `#photography`, `#collaboration`, `#contact`).

## Changing content

All project, photograph and collaboration content is in the `CONTENT` block of the `<script>` at the bottom of `index.html`.
Add a picture to `img/` and reference it with `pic('file.jpg', width, height, 'alt text')` so the grid keeps its shape uncropped.

## Fonts

Helvetica is used where installed; otherwise the page falls back to TeX Gyre Heros, embedded under the GUST Font License.
IBM Plex Mono and Inter Tight load from Google Fonts.
