# Anna Belt — THE HEAT | Double Single

Static one-page site. Plain HTML + CSS, no build step. Deploys to GitHub Pages as-is.

## Files
- `index.html` — page markup (sections are commented top to bottom)
- `styles.css` — all styling (1970s fire theme + radial-glow sections)
- `images/` — drop real photos here when you have them

## Swapping in real photos
Every photo is a labeled gray placeholder, e.g.:
```html
<div class="photo photo--hero">PHOTO HERE — header</div>
```
Replace it with an image using a relative path:
```html
<img class="photo--hero" src="images/hero.jpg" alt="Anna Belt" />
```
The labels (`header`, `appearances`, `gallery 1`…`gallery 10`) tell you which photo goes where.

## Social icons
The `SP / AM / IG / TT / YT` rounded squares are placeholders. Swap the text for
real icon SVGs and set each link's `href`. They live in the social column on the
right of the About section.

## Burn Your Photos
- **Phase 1 (done):** the on-fire button with a charred edge + ember flicker/text
  flare on hover. Clicking scrolls to the "coming soon" note.
- **Phase 2 (not built):** see the clearly-marked comment inside the `#create`
  section in `index.html` for the canvas photo-filter tool.

## Local preview
```bash
cd anna-belt-site
python3 -m http.server 4321
# open http://localhost:4321
```

## Deploy to GitHub Pages
Push these files to a repo, then enable Pages (Settings → Pages → deploy from
branch, root). All paths are relative, so it works from a project subpath too.
