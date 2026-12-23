# Christmas 2026

The things I'm making for people this Christmas, one tab each on the site
(<https://nikhilmath.github.io/2026-christmas-gifts/>):

| Tab | What |
|---|---|
| [ornaments](https://nikhilmath.github.io/2026-christmas-gifts/#ornaments) | **git merge ornaments**: personalized 3D-printable git-graph ornaments (below) |
| [haircuts](https://nikhilmath.github.io/2026-christmas-gifts/#haircuts) | working 3D-printed scissors for the people who cut my hair, with their name and Christmas 2026 |
| [maze boxes](https://nikhilmath.github.io/2026-christmas-gifts/#maze-boxes) | puzzle gift boxes: the lid only comes off by feeling your way through a maze made from the person's name |

The site opens on an **All gifts** page with one card per gift.

To add another gift type, add a tab link in the `nav.tabs` bar of `index.html`, a matching
`<main data-panel="…" hidden>` section, and a card in the `gift-cards` block of the All gifts page.

## git merge ornaments

Personalized, 3D-printable Christmas ornaments drawn as a git commit graph, in the style of
GitHub's network graph. Type some names, get print-ready files. Every letter is a commit on `main`,
read left to right from the root commit to `HEAD` (a star). Feature branches fork off and merge back
above and below the name.

![git merge christmas: the generator with six ornaments on a 256 mm print bed](docs/screenshot.png)

<img src="docs/ornament.png" alt="Close-up of the SUNEET ornament: gold letters in round commit rings on a green tag, joined by a main line from a root dot to a HEAD star, with branches above and below" width="460">

### Use it

Open `index.html` in a browser (or the GitHub Pages site). Everything runs locally
in your browser: no server, no uploads.

1. Type names, one per line (max 12 letters each, spaces are skipped, the name reads left to right).
2. Pick **CAPITALS** on or off, the **size** (70–140 %, scales X/Y only; thickness stays 3.6 mm)
   and your **print bed** (180 / 220 / 256 / 300 mm).
3. The 3D preview packs the ornaments onto print plates (5 mm margins and gaps; extra
   ornaments go to plate 2, 3, …). Names too big for the bed are flagged in red, with the largest size that would fit.
4. Download:
   - **`plate-N.3mf`**: Bambu Studio file with the two colors already assigned (recommended).
   - **`plate-N.stl`**: one binary STL per plate, for any slicer.
   - Per-ornament `.3mf` / `.stl` from the `git log` list, which also shows each ornament's size in mm.

### Print it in two colors

| Layer | Height | What |
|---|---|---|
| Base | 0 → 2.4 mm (layers 1–12) | rounded tag, hanging loop |
| Git graph | 2.4 → 3.6 mm (layers 13–18) | main, branches, commit dots, letter rings, letters, HEAD star |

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

- `main` is a horizontal 1.6 mm line. Each letter is a round commit on it: a ring Ø 11.6 with a
  1.2 mm wall, 14 mm apart (tightening to 12.8 mm for 12-letter names). `main` starts at a root
  commit dot (r = 2.2) and ends at `HEAD`, a 5-point star.
- Branches run on lanes 9.5 mm above and below `main`. They fork off a commit with a short S-bend,
  carry plain commit dots between the letters, and merge back with the mirrored S-bend. For 4+ letters
  there is one long branch on top (first letter to last) and two shorter ones below (root to the
  middle, and the middle to `HEAD`).
- Letters are real 3D text (three.js `TextGeometry` with an embedded Helvetiker Bold subset), centered
  and scaled to fit a 6 mm box with their corners inside a 3.8 mm radius, so M, W and H stay clear of the ring.
- The base is the rounded convex hull of the whole graph (3.5 mm margin), and a hanging loop
  (Ø 10 outside, Ø 5.2 hole) sits centered on top. Every ornament is 38 mm tall. Widths: MOM 69 mm,
  SUNEET 106 mm, 12 letters 177 mm (fits 220 mm+ beds at 100 %, a 180 mm bed at 95 %).
- The whole layout is one function, `ornamentLayout(letters)` in `index.html`, between the
  `LAYOUT_BEGIN` / `LAYOUT_END` markers. It returns 2D primitives (lines, dots, rings, glyphs, stars,
  base, loop) that the page extrudes into the two layers.
- In the STL the raised graph overlaps 0.2 mm into the base (2.2 → 3.6) so the shells fuse.
  In the 3MF the graph part starts exactly at 2.4 so the two colored parts touch without overlapping.

The STL writer and the 3MF/ZIP writer are hand-written in `index.html`. The only external
dependency is three.js, loaded from jsDelivr for the preview and geometry.

## Haircut scissors

A thank-you for everyone who has cut my hair: a **working pair of hairdressing scissors**,
printed flat in one go and already assembled, with **the person's name on the upper blade
and "Christmas 2026" on the lower blade** between two stars. They open and close on a
printed pivot (about 30° each way); press **Snip** in the preview to see them move.

![Haircut scissors, open](docs/scissors.png)
![Haircut scissors, closed](docs/scissors-closed.png)

Every pair is 151 × 49 mm (long names shrink to fit the blade), so four fit on a 256 mm plate
and any name fits a 180 mm bed. Same two-color files as the ornaments: blades and handles
0 to 2.4 mm on filament 1, the pivot cap, ring inlays, stars and writing 2.4 to 3.6 mm on
filament 2. The Bambu `.3mf` needs no height editing; the `.stl` needs a pause at layer 13
(Z 2.6 mm).

### How the pivot works

The two halves cross at a hub around the pivot, like real scissors:

| height | what prints |
|---|---|
| 0 – 1.6 mm | half A's hub disc (upper blade + lower ring) |
| 1.6 – 2.0 mm | air gap |
| 2.0 – 3.6 mm | half B's hub disc, with a cone-shaped hole |
| 1.4 – 3.4 mm | A's pin: straight, then a 45° cone that traps B's hub |

Outside the hub both halves are full height and 0.5 mm apart, so they never touch while
turning. B can lift at most 0.55 mm before the cone stops it, so the halves can't come apart.
Every overhang is 45° or less, so it prints without supports; only B's hub prints over the
0.4 mm gap. After printing, twist the rings firmly once to free the pivot. Keep the size at
90% or more so the gaps stay printable with a 0.4 mm nozzle.

The look came from three competing designs (classic shears, festive, modern), scored by
three judges on looks, legibility and print quality, and mechanism strength. The modern
design won, with centered writing, larger text, stars and a smaller thumb ring added from
the others.

## Maze boxes

A round gift box that is also a puzzle. A maze is cut into the outside of the body and hidden
by the lid. Two nubs inside the lid ride in the maze, so the lid only comes off if you twist and
lift your way through by feel. The name is written on the lid above "CHRISTMAS 2026", as a flush
inlay in its own color. Press
**Put the lid on** in the preview to see the closed box.

- **Two pieces, nothing else.** The body prints upright on its foot, the lid upside down.
  Every overhang (groove ceilings, nubs) is a 45° slope, so there are no supports.
- **Three colors.** In every `.3mf` the body is on filament 1, the lid on filament 2 and the name
  on filament 3. The name is a separate part that fills a 0.8 mm deep pocket in the lid wall
  exactly (two 0.4 mm walls), so it sits flush with the lid and uses under a gram per lid. The
  `.stl` is one color and has the name engraved instead.
- **Bodies and lids on separate plates.** By default all the bodies go on one plate (one color)
  and all the lids on another (lid color and name color). On the X2D that is one color per nozzle
  on the lids plate, so nothing is purged. Turn the switch off to put each body next to its lid
  instead; that plate uses all three colors.
- **One file, every plate.** On the 256 mm bed, `all plates.3mf` is a single Bambu Studio project
  with the bodies and the lids on separate plate tabs. Studio only keeps plates for a file that
  carries project settings, so the file names the stock X2D presets (printer, 0.20 mm Standard,
  three PLA Basic filaments in the page's colors) and Studio fills in the rest from its own copies.
  Each filament is listed in `inherits_group` as inheriting the stock preset with an empty
  `different_settings_to_system`; without that only the first filament resolves and the others load
  as a generic profile embedded in the file (Studio 2.9.1).
- **Printer.** The print settings on the page are written for a Bambu Lab X2D with its stock
  0.4 mm nozzles (256 × 256 mm bed, 0.2 mm layers). The second nozzle only reaches 235.5 mm of the
  bed's width, so check the layout in Bambu Studio.
- **A maze per name.** The maze is a random perfect maze seeded by the letters, so a name always
  gets the same maze. It repeats every half turn (one copy per nub). The closed position is a
  dead-end pocket in the bottom row that is entered sideways, so a closed lid cannot be pulled
  straight off. The way in is the top-row cell furthest from it.
- **Size.** The size slider goes from 80% to 300% and starts at 150%, where a closed box is
  72 mm across and 73 mm tall (2.8 × 2.9 inches) with a space about 56 mm wide and 69 mm deep
  inside, and uses about 110 g of PLA. At 265% it is 4.7 × 5 inches and about 340 g. At 100% it is a 49 mm pocket-size box (36 mm wide inside,
  about 40 g). Above 100% the grooves, nubs and writing grow with the box, so the maze stays
  around 10 × 7 cells instead of getting longer. The clearances (0.35 mm between lid and body, 0.85 mm each side of a
  nub in its groove) are the same at every size.
- **Cost.** Set your filament price per kg and the list shows the weight and filament cost of
  each set (body and lid) and the total. The weight is the solid volume, so it is an upper bound.
- **Solution.** Hover the maze details next to a name in the list: `↺` `↻` turn the lid
  counter-clockwise / clockwise seen from above, `↑` `↓` lift or push it, each with a step count.

The code is between the `MAZEBOX_BEGIN` / `MAZEBOX_END` markers in `index.html`. Both pieces are
"ring solids": stacks of rings around the z axis whose radius changes with the angle, so the
grooves, nubs and the pocket for the writing are part of one closed surface; the writing inlay is
a third mesh built on the same grid, so it matches the pocket exactly. `checkMazeBox(model)` walks the
nubs along the solution and reports the smallest gap between lid and body, and confirms that
lifting or turning the closed lid the wrong way is blocked. The fit has not been test-printed yet.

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
