# [sander.lijbrink.dev](https://sander.lijbrink.dev/)

Open `index.html` in a browser to preview the site. The HTML, styles and entrance script live in that file. No dependencies or build step are required.

Keep the portrait preload’s `imagesrcset` and `imagesizes` in sync with the portrait’s `srcset` and `sizes`. The profile and background fade in together once both images decode. After 1.5 seconds the text and ready images appear while any remaining image finishes loading. The content remains visible without JavaScript.

GitHub Pages serves the files directly. Keep `.nojekyll` and `CNAME` when publishing.
