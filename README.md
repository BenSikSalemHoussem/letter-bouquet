# Letter bouquet

An interactive 3D bouquet of roses made entirely of glowing letters. One HTML file, plain WebGL 2, no build step and no JavaScript libraries.

- Drag to turn, pinch or scroll to zoom, tap to send light through the petals
- "Make it yours" changes the name, message and rose colour (saved in that browser only)

## Run it

Open `index.html` in a browser.

## Change the bouquet for everyone

Edit this line near the top of the script in `index.html`:

```js
const DEFAULTS={who:'you',text:'Yours, in every season',theme:'pink'};
```

Themes: `pink`, `red`, `white`, `violet`.

## Deploy on GitHub Pages

Settings > Pages > Deploy from a branch > `main`, `/ (root)`.
