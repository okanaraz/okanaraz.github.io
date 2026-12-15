# okanaraz.github.io

Personal academic homepage, served by GitHub Pages at <https://okanaraz.github.io>.

Plain HTML and CSS — no Jekyll, no build step, no dependencies. Edit `index.html`,
commit and push; the site redeploys in about half a minute.

```
index.html             the whole page
assets/css/style.css   all styling; colours and column width are variables at the top
assets/img/            favicon and images
.nojekyll              serve the files as-is
```

## Local preview

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Editing

**News** — one `<div class="ni">` per entry, newest first: a `<span class="when">`
date and a `<span>` of text.

**Publications** — one `<article class="pub">` per paper: a `<span class="year">`
followed by a block holding the title, authors and venue.

**Colours and width** — the `:root` block at the top of `style.css`. Changing
`--accent` re-themes links and labels at once.

**Photo** — `assets/img/profile.jpg`, square. To swap it:

```sh
sips -s format jpeg -c 658 658 new-photo.jpg --out assets/img/profile.jpg
sips -Z 600 assets/img/profile.jpg
```

**Printing** — a print stylesheet drops the link row, so `Cmd-P` gives a clean handout.

A paper can carry teaser media and an expandable abstract, as the VALP entry does:
`<article class="pub has-media" style="--media-w:200px">` adds a media column (132px
unless `--media-w` says otherwise) holding a `.media-grid` (`--cols` per row; a
`.media-cell.wide` spans the row) of `<video data-autoplay muted loop playsinline>`
clips with posters, which play only while on screen. Give each cell its `aspect-ratio`
inline. The abstract is a `.linklike` button whose `aria-controls` names an
`.abstract` block (`.abstract-body`, optionally preceded by a `.tldr`), placed after the text column so it opens
under both columns. Media live in `assets/pubs/<paper>/`; keep clips small (H.264,
no audio, ~240px squares).
