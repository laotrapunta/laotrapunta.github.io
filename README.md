# laotrapunta-web

Link-in-bio page for **La Otra Punta**, served with GitHub Pages.

Plain static HTML and CSS: no build step, no dependencies.

## Structure

```
index.html            Page markup, meta and Open Graph tags
styles.css            Styles (brand palette, light/dark via prefers-color-scheme)
favicon.ico/.svg      Favicons
apple-touch-icon.png  iOS home screen icon
assets/               Logos (light/dark) and the 1200x630 Open Graph image
.nojekyll             Tells GitHub Pages to serve files as-is
```

## Local preview

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

## Deploy

GitHub Pages serves the `master` branch root. Every push to `master` publishes.

## Brand

- Colors: paper `#F1ECE2`, ink `#1B1A17`, thread red `#D7332B`, graphite `#6B655B`, sand `#CFC7B8`.
  Red is only used for graphics and focus rings, never for small text (contrast).
- Type: logo is outlined (Bricolage Grotesque 800); body text is IBM Plex Sans (Google Fonts).
- Social icons: [Simple Icons](https://simpleicons.org/) (CC0).
