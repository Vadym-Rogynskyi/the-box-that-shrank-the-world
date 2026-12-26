# The Box That Shrank the World

Load a ship by hand, then load it with containers. The difference between those two minutes is why your shirt is so cheap.

**Live site:** https://vadym-rogynskyi.github.io/the-box-that-shrank-the-world/

![Screenshot of The Box That Shrank the World](cover.jpg)

## What it does

- Two loading games against the same clock
- Crane you swing yourself with a real pendulum
- Ship growth drawn to scale from 58 boxes to over 20,000
- Cost-per-ton slider using historic figures
- What one box holds

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
