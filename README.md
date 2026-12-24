# App Previews

Interactive HTML previews of Flutter apps, built by the `app-preview` skill.

- Local folder: `D:\flutter_workspace\flutter_Projects\app-previews`
- Public repo: `https://github.com/Korya0/app-previews.git`
- Live site (GitHub Pages): `https://korya0.github.io/app-previews/`

Each project gets its own folder: `<slug>/index.html` + `<slug>/app/` (the real Flutter web build).
Root `index.html` is the gallery linking to every preview.

## View locally
```bash
python -m http.server 8080 -d .
# open http://localhost:8080
```
`file://` does not work for the embedded Flutter web app — always serve over HTTP.

## Add or update a preview
Run the `app-preview` skill on a Flutter project. It builds into `<publish_dir>/<slug>/`
(default `../app-previews`) and regenerates the root gallery. Ask before pushing.
