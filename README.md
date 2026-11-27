# ahmedlotfi.dev

**Live:** <https://ahmedlotfi.dev>

Personal portfolio of **Ahmed Lotfy Mahfouz**, Technical Team Lead (.NET and production AI) in Dubai.
The résumé is written on a 3D whiteboard, and Lumo, a small robot with a flashlight, gives the tour:
he flies from section to section, lights up what he is talking about and reacts to each part.

## Highlights

- **One source of truth**: the résumé is plain HTML inside `index.html`. At runtime the board reads it
  and draws every section in marker (Canvas 2D textures on a three.js scene), so editing the text updates the board.
- **Two layouts**: one long horizontal wall (the default) or one big board. `H` switches, and the choice is remembered.
- **Guided tour**: auto-play with a progress bar, or steer with the arrow keys, scroll, swipe, or a click on any part
  of the board. Each section has its own link (`/#contact`, `/#products`).
- **Text version**: a full HTML version of the same content (`T`, the Text version button, or `?text`). Screen readers,
  browsers without WebGL 2 and visitors without JavaScript get it automatically.
- **Print = CV**: printing the page produces a clean résumé, with link URLs written out.
- **Case study** ([`dgx-llm.html`](dgx-llm.html)): four AI workloads in production on self-hosted LLMs
  (Ollama on NVIDIA DGX) behind one .NET abstraction.
- **Easy on devices**: 60 fps only while something moves, a quality ladder that first drops Lumo's shadow and then
  the resolution on slow devices, and `prefers-reduced-motion` turns off the motion.

## Stack

Plain HTML, CSS and JavaScript with no build step. three.js 0.187 loads from jsDelivr, with esm.sh and unpkg as
fallbacks. Fonts are Shantell Sans and Atkinson Hyperlegible, self-hosted (latin subsets, about 200 KB).
Served as Cloudflare Workers static assets.

## Structure

```text
index.html                the site: résumé markup, styles and the 3D board
dgx-llm.html              case study: production AI on-premises
resume.html               printable A4 résumé in the site's style
Ahmed-lotfy-resume.pdf    résumé PDF (exported from FlowCV)
og-image.jpg              social preview for the site (1200 x 630)
og-dgx.jpg                social preview for the case study (1200 x 630)
certificates/             credential images (original plus web thumbnail)
fonts/                    woff2 (latin subsets)
_headers                  Cloudflare cache rules for fonts
wrangler.jsonc            Cloudflare Workers config
```

## Editing content

Edit the résumé inside `<main id="resume">` in `index.html`. Elements with `data-stop` become stops on the tour:
`data-nav` is the label in the tour bar, `data-say` is Lumo's line, `data-mood` is his reaction and `data-prop`
an accessory (`idea`, `sign` or `cap`). On links, `data-short` is the button label and `data-board` the text
drawn on the board. A project card without a link shows its `data-note` (default "internal system").

## Running locally

Serve the folder over HTTP, because `file://` breaks the font preloads:

```sh
python3 -m http.server 8765
```

URL parameters: `?text` (text version), `?layout=board` or `?layout=strip`, `?manual` (no auto-play),
`?still` (no motion), `?quality=low` or `?quality=high`. In the browser console, `lumo` drives the board,
for example `lumo.go('contact')`, `lumo.layout()`, `lumo.settle()` and `lumo.stats()`.

## Social previews

`og-image.jpg` and `og-dgx.jpg` are screenshots taken at 1200 x 630 (rendered at 2x, then scaled down).
For the board: open `index.html?layout=strip&manual`, move the HUD out of the frame, run `lumo.go(0); lumo.settle(3)`
and capture once the speech bubble has finished typing.

## Resume

`Ahmed-lotfy-resume.pdf` is exported from FlowCV. `resume.html` is an A4 version in the site's style; to publish it
as the PDF instead, render it with headless Chrome from the repo root (it fits on two pages):

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer \
  --print-to-pdf="$PWD/Ahmed-lotfy-resume.pdf" "file://$PWD/resume.html"
```

## Contact

<ahmedlotfiali@gmail.com>, [LinkedIn](https://www.linkedin.com/in/ahmed-lotfi-ba2206111), [GitHub](https://github.com/AhmedLotfi)
