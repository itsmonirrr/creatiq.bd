# CreatIQ

Website for **CreatIQ**, a studio that makes talking head edits, motion videos, scripts and voice overs.

It is a static site: plain HTML, CSS and JavaScript, with no build step and no dependencies. It works on GitHub Pages.

## Files

```
index.html        page
css/style.css     styles, animations, responsive layout
js/main.js        menu, scroll reveal, 3D mouse tilt, cursor, typewriter
js/particles.js   3D particle sphere in the hero (canvas)
assets/           logo, favicon, share image
```

## Run locally

Open `index.html` in a browser. You can also serve the folder:

```
python3 -m http.server 8000
```

## Publish on GitHub Pages

1. Push this folder to a repo named `creatiq`.
2. Go to **Settings → Pages**. Under **Source**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`.
3. The site goes live at `https://<your-username>.github.io/creatiq/`.

## To fill in

- `[Project name]` cards in the **Work** section: add your real videos or thumbnails.
- `[Your name]` / `[Your brand]` on the talking head phone mockup.
