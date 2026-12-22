# [sander.lijbrink.dev](https://sander.lijbrink.dev/)

A responsive HTML and CSS site with automatic light and dark modes. No dependencies or build step are required.

Open `index.html` in a browser to preview the site. Edit the content in `index.html` and the layout and colors in `styles.css`.

GitHub Pages serves the files directly. Keep `.nojekyll` and `CNAME` when publishing.

After editing `styles.css`, run `shasum -a 256 styles.css` and use the first 12 hexadecimal characters as the `?v=` value in the stylesheet link in `index.html`. This gives the updated CSS a fresh URL.
