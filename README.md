# Fatima Aliyu — portfolio

One-page portfolio built on the 8B "OUTRE" template (MIT, see LICENSE). Open `index.html` in a browser, or upload this folder (`index.html`, `plates/`, `LICENSE`) to any static host: GitHub Pages, Netlify, Vercel.

## Swap in your own work
The images in `plates/` are generated drawing placeholders, not project work. Replace them with your renders, drawings and photos, keeping each slot's shape:

| Slot | File | Shape |
|---|---|---|
| First-screen panel | `hero.svg` | portrait 2:3 |
| Small thumbnail | `thumb.svg` | square |
| Stacked cards under the statement | `about-plan.svg`, `about-stack.svg` | 4:5 |
| Four projects (A-101 to A-104) | `work-*.svg` | 4:5 |
| Path previews (Bartlett, MIT, Boston, Zaria) | `place-*.svg` | 4:5 |
| Research | `research.svg` | square |
| Mass timber wide image | `mass-timber.svg` | wide, about 16:10 |
| Practice | `practice.svg` | 5:4 |
| Process studies (exactly six) | `study-*.svg` | square |

When you change a file name, update its `src`, `width`/`height` and `alt` in `index.html`.

## 3D
The floating models in Process Studies and the draggable surface in Research are drawn with three.js r128, loaded from cdnjs only when those sections come near. The models are built in code in `scene-script:models` (`tower`, `frame`, `hypar`, `dome`, `louvres`); their spots are in the `wide` and `narrow` lists as `[model, x %, y %, size, depth]`. With reduced motion they render once, standing still. Without WebGL or the network, the page shows the flat plates as before.

## Keep in step
- Large words are sized from `style="--len:N"` (number of characters, spaces included): Fatima 6, Aliyu 5 (both copies of the title), `# Model # Build` 15 (both copies), Projects 8, Mass timber 11, Process 7, Studies 7, footer Aliyu 5.
- The toolkit has exactly five bands; the studies section exactly six images.
- Each project's details live in its `<dialog class="dwg">` sheet near the end of `<main>`.

## Still to add if you want them
- A LinkedIn, ORCID or Google Scholar link (footer, third column).
- Titles of the ACADIA and CAADRIA papers (In detail → Teaching and publications).
- A downloadable CV PDF.
