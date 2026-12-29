# ROSSO — The Art of Speed

[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f.svg)](LICENSE)

[![Build and checks](https://github.com/Dev-belani15/rosso-art-of-speed/actions/workflows/ci.yml/badge.svg)](https://github.com/Dev-belani15/rosso-art-of-speed/actions/workflows/ci.yml)

**An interactive cinematic tribute to the Porsche 550 Spyder.**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white) ![Scroll Animation](https://img.shields.io/badge/Scroll--Driven-Motion-DA3B2D) ![Static](https://img.shields.io/badge/Static-No_backend-2ea44f)

ROSSO is a visual storytelling experience celebrating automotive form, craftsmanship, and motion. The interface uses a curated collection of photography, cinematic films and typography to reveal different perspectives on the classic racing roadster.

[**Open live experience**](https://rosso-art-of-speed-nine.vercel.app/)

## Features

- **Cinematic scroll journey** — progress through art-directed storytelling chapters.
- **Interactive studio** — explore the car using the sequence slider or keyboard controls.
- **Selectable collection** — choose thumbnail images to open distinct stories and viewpoints.
- **Coordinated motion** — responsive transitions between bodywork, cockpit, heritage and driving scenes.
- **Static and portable** — all required visual media are included; no packages, API keys or backend are needed.

## Getting started

Extract the full folder. Open `index.html` in a modern browser, or serve it locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/`. Keep the `media/` folder beside the page. External history and credit links require internet access.

### Controls

Scroll through chapters. Drag horizontally over the car, use the slider, or focus the studio view and press the left/right arrow keys. Select collection thumbnails to enter stories. Escape closes the menu.

## Project structure

- `index.html` — visual narrative and chapter structure
- `styles.v10.css` — design system and responsive styling
- `app.v10.js` — motion, scroll and interaction logic
- `media/` — six films, preview images and archival photographs

Deploy the extracted files to a static host that supports MP4 byte-range requests.

## Sources and credits

The six silent films are digital interpretations made with Google Flow. The repository's V10 media has modified visible generation marks. Archival photography credits and license links appear in the page footer. ROSSO is an independent creative portfolio project, not an official Porsche website.

Created by [Dev Belani](https://github.com/Dev-belani15).

## Project guidelines

[Contributing](CONTRIBUTING.md) · [Security policy](SECURITY.md)

## License and attribution

Original source code and documentation: [MIT License](LICENSE). Third-party assets and media retain their respective terms; see [NOTICE.md](NOTICE.md).
