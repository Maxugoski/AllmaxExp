AllmaxEXp theme — SCSS build instructions

This repository includes SCSS sources in `assets/scss/` and a compiled stylesheet `assets/css/main.css`.

Quick start (Windows PowerShell):

1. Install dev dependencies (one-time):

   npm install

2. Build compiled CSS once:

   npm run build-css

3. Watch SCSS for changes during development:

   npm run watch-css

Notes:
- The `build-css` script compiles `assets/scss/main.scss` to `assets/css/main.css` using the Dart Sass package. The compiled file is compressed for production.
- Remove the `--no-source-map` flag from the script if you want source maps.
- If you prefer to host Google Fonts locally for privacy/performance, update `ea_theme_fonts_url()` in `functions.php` and include the font files in the theme.

If you'd like, I can add a simple npm `devDependencies` lock file or include an automated build step (husky/gh-actions) to compile SCSS on commit/publish.