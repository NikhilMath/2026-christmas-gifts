# $ 2026 christmas

The things I'm making for people this Christmas, one tab each on the site
(<https://nikhilmath.github.io/2026-christmas-gifts/>):

| Tab | What |
|---|---|
| [ornaments](https://nikhilmath.github.io/2026-christmas-gifts/#ornaments) | **git merge ornaments**: personalized 3D-printable git-graph ornaments (below) |
| [haircuts](https://nikhilmath.github.io/2026-christmas-gifts/#haircuts) | haircut services and booking |

To add another gift type, add a tab link in the `nav.tabs` bar of `index.html` and a matching
`<main data-panel="…" hidden>` section.

## git merge ornaments

Personalized, 3D-printable Christmas ornaments shaped like a git branch graph.
Type some names, get print-ready files. Every letter is a branch that forks off
`main`, holds its letter in a commit tile, and merges back in. `HEAD` is the star on top.

![git merge christmas: the generator with six ornaments on a 256 mm print bed](docs/screenshot.png)

<img src="docs/ornament.png" alt="Close-up of the SUNEET ornament: a green tree with a gold git graph, letters reading bottom to top" width="460">

### Use it

Open `index.html` in a browser (or the GitHub Pages site). Everything runs locally
in your browser: no server, no uploads.

1. Type names, one per line (max 12 letters each, spaces are skipped, the name reads bottom to top).
2. Pick **CAPITALS** on or off, the **size** (70–140 %, scales X/Y only; thickness stays 3.6 mm)
   and your **print bed** (180 / 220 / 256 / 300 mm).
3. The 3D preview packs the ornaments onto print plates (5 mm margins and gaps; extra
   ornaments go to plate 2, 3, …). Names too big for the bed are flagged in red.
4. Download:
   - **`plate-N.3mf`**: Bambu Studio file with the two colors already assigned (recommended).
   - **`plate-N.stl`**: one binary STL per plate, for any slicer.
   - Per-ornament `.3mf` / `.stl` from the `git log` list, which also shows each ornament's size in mm.

### Print it in two colors

| Layer | Height | What |
|---|---|---|
| Base | 0 → 2.4 mm (layers 1–12) | tree silhouette, trunk, hanging loop |
| Git graph | 2.4 → 3.6 mm (layers 13–18) | main line, branches, commit dots, letter tiles, letters, star |

Everything prints flat with no supports. Recommended settings: **0.2 mm layers, 0.2 mm first layer**,
2–3 walls, 15 % infill, supports off.

#### Bambu Studio with an AMS (the `.3mf`, no height editing)

Each ornament in the 3MF is one object with two parts: **base → filament 1** and
**git graph → filament 2**. The color switch at 2.4 mm comes from the parts themselves,
so you don't touch the layer slider.

1. Open `plate-1.3mf`. Bambu Studio notes that it loads "geometry data only". That's
   expected: the file carries no printer settings, so your own printer and process presets stay as they are.
2. Set filament 1 to the base color (e.g. green) and filament 2 to the graph color (gold, white, red).
   If you only have one filament in the list, add a second with **+**.
3. Use a `0.20mm` process preset with supports off. Optional: turn off **Prime tower** (Others tab);
   there is only one color change per plate.
4. Slice, check that the graph shows in color 2 from 2.4 mm up, and print.

#### Any slicer, or no AMS (the `.stl` + a pause)

1. Import the plate STL. Layer height 0.2 mm, first layer 0.2 mm. Slice with the base color loaded.
2. In Bambu Studio's preview, drag the layer slider to **layer 13** (label `2.60`), right-click and
   choose **Add pause** (or **Change filament** with an AMS). Swap to the graph color when it pauses.
3. PrusaSlicer / OrcaSlicer / Cura: add a color change (M600) or pause at Z = 2.6 mm.

### The geometry

All dimensions in mm, at 100 % size.

- `main` is a vertical 1.6 mm line with commit dots (r = 2.2) at a 9 mm pitch.
- Letter *i* forks from commit *i*, curves out to a 10 × 10 tile (1 mm wall), and merges back
  into commit *i + 1*. Branches alternate right/left and step 2.4 mm closer to `main` per letter
  going up, so the boughs form a tree.
- Letters are real 3D text (three.js `TextGeometry` with an embedded Helvetiker Bold subset),
  centered and scaled to fit a 6 × 6 mm box inside the tile.
- The base is the convex hull of all tiles and the star, grown by 4 mm with round corners,
  plus a 12 mm wide trunk and a hanging loop (Ø 10 outside, Ø 5.2 hole) above the star.
- In the STL the raised graph overlaps 0.2 mm into the base (2.2 → 3.6) so the shells fuse.
  In the 3MF the graph part starts exactly at 2.4 so the two colored parts touch without overlapping.

The STL writer and the 3MF/ZIP writer are hand-written in `index.html`. The only external
dependency is three.js, loaded from jsDelivr for the preview and geometry.

## Run locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` straight from disk also works while online.

## Host it on GitHub Pages

Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**, then pick
`main` and `/ (root)` and save. The site appears at `https://<user>.github.io/<repo>/` within a minute or two.

## Ideas for later

Ornaments:

- A QR code on the back of each ornament that links to a personal message.
- A commit-message line like `merge: suneet -> family`.
- A 3MF with filament colors embedded as well.

## Credits

- [three.js](https://threejs.org) (MIT) for the preview and geometry.
- Helvetiker Bold, © 2004 MAGENTA Ltd., used under its license (the full text is embedded in the
  font JSON at the bottom of `index.html`).
