<div align="center">

# Barro Vivo · Ceramics studio landing page

**A sales page for classes at a fictional ceramics studio in São Paulo, built with HTML and CSS only in a single file, with the pottery and the chart drawn in code.**

[![Live demo](https://img.shields.io/badge/demo-live-1E40AF?style=flat-square)](https://betobelch.github.io/barro-vivo/)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![SVG](https://img.shields.io/badge/SVG-FFB13B?style=flat-square&logo=svg&logoColor=black)
[![MIT License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

[🇧🇷 Português](README.md) · 🇺🇸 English

**[Open the page](https://betobelch.github.io/barro-vivo/)**

</div>

![Top of the page: "A cup made by you. Fired at 1,240 °C.", a button to book the trial class and a vase, a bowl and a mug drawn with CSS only](docs/1-topo.webp)

> Barro Vivo ("living clay") is a fictional brand created for demonstration. Prices, copy and plans are made up; the address, opening hours and WhatsApp in the footer are placeholders. The page is in Portuguese.

## The problem

Studios and craft schools sell an experience, not an off-the-shelf product. Someone who has never touched clay needs
to understand what they will do, how long it takes, what they take home and what it costs before booking. Many pages
like this rely on generic stock photos and vague copy, weigh several megabytes and fail to convey that the people
behind them know their craft.

## The solution

A complete single-file landing page that explains the experience from start to finish and leads to a booking:

- **Hero** with the promise, the call to book a trial class and three pieces of pottery (vase, bowl and mug) drawn with CSS only, scaling with the screen.
- **Classes** in three formats: wheel throwing, hand building and glazing.
- **Process** in five steps, with an **SVG chart of the firing curve** (bisque at 950 °C, glaze at 1,240 °C).
- **Glazes:** celadon, cobalt blue, tenmoku and matte white.
- **Plans** with three options, one highlighted, a **FAQ** and a **booking form**.
- **Real craft details:** firing temperatures, about 12% shrinkage and real glaze names, so the page sounds like the people who teach the class.

| | | |
|---|---|---|
| ![The five process steps with the firing curve chart](docs/2-processo.webp) | ![The three plans, with the middle one highlighted](docs/3-planos.webp) | ![Three screens on mobile](docs/4-celular.webp) |

### Design decisions

- **A single strong color:** cobalt blue appears in the process section, the buttons and the highlighted plan; everything else uses slightly greenish neutrals.
- **Pottery in CSS**, with percentage widths and `aspect-ratio`, instead of photos: it loads instantly and stays sharp on any screen.
- **Numbers only where there is a sequence:** the five steps are a real ordered list.

## Tech stack

Semantic HTML, CSS (custom properties, grid, flexbox, `aspect-ratio`), hand-written SVG and a minimal script for the
sample form notice. Google Fonts (Instrument Serif, Hanken Grotesk and DM Mono), with system fonts as fallback.

## Results

- **Live** on [GitHub Pages](https://betobelch.github.io/barro-vivo/) and as a demo in the [Bit & Traço](https://any.bittracos.workers.dev/demos/barro-vivo/) portfolio.
- **A single file of about 28 KB** with no images at all: every illustration is CSS and SVG.
- **Accessible:** links and buttons at least 44 px tall, visible keyboard focus, a `<label>` on every field, `aria-label` on the chart and the pottery, a minimum 16 px side margin and smooth scrolling only for users who have not asked for reduced motion.
- **Responsive:** a fluid layout that collapses to one column on narrow screens.

## Running locally

No build and no dependencies. Open `index.html` in a browser or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

To publish, upload `index.html` to any static host.

## Customizing

**Colors and typography:** everything lives in the `:root` variables at the top of the CSS. To change the main color, change only `--accent`.

| Variable | Used for |
| --- | --- |
| `--accent` | Strong color: process section, buttons and highlighted plan |
| `--ground` | Page background |
| `--ink` | Main text and footer |
| `--muted` | Secondary text |
| `--line` | Lines and borders |
| `--glaze-*` | Colors of the pottery in the hero |
| `--display`, `--body`, `--mono` | Font families |

**Content:** the copy lives directly in the HTML, one `<section>` block per section. To rebrand, edit the `<title>`,
the `meta description`, the name in the header and footer, the plans and the footer placeholders
(`[ENDEREÇO DO ATELIÊ]` address, `[HORÁRIO DE FUNCIONAMENTO]` opening hours, `[WHATSAPP]`).

**Firing chart:** SVG with `viewBox="0 0 580 256"`. X axis: 0 to 16 hours, 30.75 px per hour, starting at x = 48.
Y axis: 0 to 1,300 °C, with 0 °C at y = 220 and about 0.138 px per degree. To change the curve, edit the points of the
`<polyline>` and `<polygon>` using these scales and move the peak marker.

**Form:** it does not send data; the script at the end of the file cancels the submission and shows a sample message.
For real use, replace that snippet with a call to your backend or a form service.

## Project structure

```
index.html
├── <style>    tokens in :root, then one CSS block per section
├── <body>     hero, classes, process, glazes, plans, FAQ, booking, footer
└── <script>   only the sample form notice
docs/          screenshots
```

## License

[MIT](LICENSE). The Barro Vivo brand is fictional.

---

<div align="center">

Made by **Roberto Belchior** · [Bit & Traço](https://any.bittracos.workers.dev)

</div>
