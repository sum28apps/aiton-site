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
- Sticky blurred header, hero, six ecosystem cards, stats band, footer.
- Ecosystem cards (open in a new tab unless noted):
  - AITON DRAMA & MARKETING → https://drama.aiton.it/
  - AI STUDIO & PLATFORM → https://studio.aiton.it/
  - VIDEO & FILMS → https://video.aiton.it/
  - SOCIAL MEDIA ACADEMY → https://drama.aiton.it/academy
  - AITON AI（智能体）→ platform-password dialog, then https://studio.aiton.it/content/robots
  - Agentic AI Software for Bank & Loan → platform-password dialog (target URL to be added in `PLATFORMS.bank.url`)
- The password dialog is only an entry screen; real access control is enforced by each target platform.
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
