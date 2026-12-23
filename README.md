# onpu.dev

Static site for Onpu, the publisher of [Brano](https://github.com/ro-ag/brano).
Served by GitHub Pages from the `main` branch at https://onpu.dev.

- `index.html` landing page
- `brano/` Brano product page (`index.html` English, `es/index.html` Spanish; `home.css` for this page, `brano.css` shared with the pages below, `fonts/` with their OFL licences, `img/` screenshots at 2x, with a 1200 px copy of each full window, and `brano-share.jpg` for link previews)
- `brano/help/` Brano help (`index.html` English, `help.css`, `media/` screen recordings as MP4 with WebP posters); Spanish at `brano/es/help/index.html`, sharing the same CSS and media
- `brano/download/` says that the next beta is coming while there is nothing to download (`index.html` English, `download.css`); Spanish at `brano/es/download/index.html`. The page with the package list and checksums, and `download.js`, which read `brano/latest/latest.json` from https://downloads.onpu.dev, are in the git history before this change
- `brano/releases/` Brano release notes (`index.html` English, `releases.css`); Spanish page chrome at `brano/es/releases/index.html`. Both are generated from Brano's `CHANGELOG.md` by `tools/release_notes.py`; do not edit them by hand
- `privacy.html` privacy policy referenced from the Microsoft Store listing
- `CNAME` custom domain for GitHub Pages

No build step. Edit the HTML, commit, push. The one generated part is the
release notes; after each Brano release run:

```sh
python3 tools/release_notes.py /path/to/brano/CHANGELOG.md
```
