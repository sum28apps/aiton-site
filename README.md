# AITON Intelligence — Website

Static one-page site implemented from the Claude Design project
["Aiton Intelligence website mockup"](https://claude.ai/design/p/a092ebe8-3ca0-4b25-a13b-9b2d6069b6d5?file=AITON+Intelligence.dc.html)
(file: `AITON Intelligence.dc.html`).

## Structure

- `index.html` — the whole site (markup, styles, and the intro-overlay script)
- `assets/21956.jpg` — stone mansion at sunset (Residential + AITON AI cards)
- `assets/21957.jpg` — poolside terrace at sunset (hero background + Bank & Loan card)
- `assets/21958.jpg` — luxury interior with ocean view (intro overlay + Flipper card)
- `assets/21959.jpg` — aerial estate at dusk (Commercial + Film & Media cards)

## Behavior

- Full-screen serif intro splash; click anywhere (or Enter / Space) fades into the homepage.
- Sticky blurred header, hero, maintenance notice, six ecosystem cards, stats band, footer.
- The Residential / Commercial / Flipper cards link to their live preview sites (open in a new tab).
- Responsive: 3 → 2 → 1 card columns; nav links hide below 1024px.

## Preview

```sh
python3 -m http.server 8043
# open http://localhost:8043
```

## Note on images

The four images are the design project's originals (downloaded 2026-07-21 from the design's
signed CDN URLs and converted PNG → JPEG), mapped to the same spots as in
`AITON Intelligence.dc.html`.
