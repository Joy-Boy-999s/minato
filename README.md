# B. Neeraj Kumar — Portfolio

A single-page portfolio for a full stack developer, set inside a live WebGL harbour. It opens at night; a
switch in the header turns it to early morning. The résumé is the content; the port is the room it is read in.

**Sections:** About · Projects · Experience · Contact — driven by one continuous camera move down the harbour
as the page scrolls.

## Editing the content

Every word of the résumé lives in the HTML at the top of `index.html` — the hero, `#about` (summary, figures,
skills board), `#projects` (three cards), `#experience` (two roles, seven plates), `#contact`, and the
footer. Nothing in the 3D scene needs touching to change any of it.

Each project is one `article.card[data-project]`. Its visible face is an inline SVG system diagram (`.viz`), a
status pill, a summary, stack tags and a **View Code ↗** link. The long write-up sits in the card's hidden
`.proj-detail` block: clicking the card copies that block and the diagram into the shared detail drawer
(`#pdrawer`), so a project is edited in exactly one place. SVG ids inside a diagram are re-prefixed when it is
cloned, so markers never collide.

Only the hero's small framed view (`.peek`, `data-view="3"`) is still a live WebGL viewport; it is also the
pause/resume control for the harbour.

### Contact form

`#cform` works with no backend: with no endpoint it opens the visitor's mail app with the message filled in. To
receive submissions directly, set **one** of these on the form:

- `data-endpoint="https://formspree.io/f/<your-id>"` — Formspree
- `data-endpoint="https://api.web3forms.com/submit"` and `data-access-key="<your-key>"` — Web3Forms

The `_gotcha` field is a honeypot and stays hidden.

## Deploying

It is a static folder — `index.html`, `minato-assets/`, and the root files `resume.pdf`, `og-image.jpg`,
`favicon.svg` and `apple-touch-icon.png`. Any static host works. The canonical URL and the Open Graph and
Twitter images point at `https://www.neerajkumar.dev/`; change those `<head>` tags if the site moves. For GitHub Pages, push the
folder contents to the repo (`.nojekyll` is already there so the asset directory is served as-is); every path
is relative, so it also works from a repository subpath.

## What it does

- Moves a live WebGL camera down a harbour as the page scrolls, from the head of the wharf out through the mouth and past the gate.
- Builds the sea, the stone wharf and its two moles, the machiya street, the storehouses, the beacon tower, the jetties, the boats working and moored in it, two trading ships standing in from sea, the strung chōchin, the cherries, the offshore torii, the moon and its glitter path procedurally, at runtime.
- Displaces the water in the vertex shader by a sum of four travelling waves, damped inside the moles where the
  harbour is sheltered, and mirrors that same sum in JS. Each moored hull reads the surface at her bow, stern
  and both sides, so she pitches along her keel and rolls across her beam, with damping, rather than along the
  world axes. The glints, light pools, moon path and ripples are displaced by the same sum in their own
  shaders, so they lie on the water instead of popping through it.
- Grows the far shore as terrain, in layers that pale and cool with distance: a snow peak framed by the gate,
  hills under cedar, broadleaf and pine drawn tree by tree from back to front, and a near headland with farmhouses
  and a pagoda. Two pine-topped rocks stand off it. Each lamp on the water belongs to a house with a lit window,
  and the hills are mirrored in the strait by a shader that follows the line of sight off the moving surface.
- Hangs the sky as it looks half an hour after sunset, facing away from the sun: night blue overhead, a dusty
  rose band, and the blue-grey shadow of the earth along the horizon. The **cloud** is a perspective deck, broad
  overhead and crowded toward the horizon, with moonlight marched through it so edges near the moon are lit and
  the undersides stay dark. Behind it are 2,600 stars, which fade toward the horizon and in the moon's glare.
- Draws the **moon** pixel by pixel on a sphere: the near-side seas in their real places, bright rays from the
  young craters, and well over a thousand craters that crowd toward the limb, lit from one side so the far edge falls into shadow.
- Stands a seventeen-metre **ōtorii** in the strait, built like the ones that stand in the sea. The pillars are
  whole trunks, uneven and wider at the foot, each braced by two smaller posts tied through it. The feet are
  spliced and bound with iron, sound wood is let in where the trunk had rotted, and the long beams are scarfed
  and pegged, with metal-cased ends. Above them, rafters carry a roof of layered cypress bark with barge boards
  and a boxed ridge. The name board hangs in a carved frame, and gulls sit on top.
- Hangs a **straw rope** of three twisted strands between the pillars, tied off round both, with cut-straw
  tassels and folded papers that stir in the wind.
- Weathers the gate per pixel. Rain streaks run down from under each beam and the red has bleached in patches.
  The tide is read off world height: wet at the foot, then weed, barnacles, and bare wood where the lacquer has
  gone, with uneven edges and a torn ring of foam on the water.
- Builds the **dock** the way one is built: coursed stone walls under hand-set coping, wet flagstones, round mole
  heads with boulders tipped against them, raking piles cut at different heights, and jetties laid a board at a
  time with rails, ladders, straw fenders and a lamp at the end. Anything standing in the sea carries the tide in
  its vertices: dark and wet at the foot, a belt of weed, then a pale line of salt.
- Builds each **wasen** as the real boats were, edge-joined from a few wide planks: a flat bottom, a flared lower
  strake and a near-upright upper one, with beams through the sides, ribs, loose floorboards, a sedge-mat canopy
  on bamboo hoops, a furled sail, a sculling oar and her own working gear. The four differ in size, fit-out and age. Each
  rides at a light draught, and her mooring lines follow her as she moves.
- Brings in a **bezaisen**, the coastal trader that carried rice and sake: high stern, raked stem, one mast, and
  one large sail sewn in strips. A second stands further out, seen through the gate.
- Works the harbour with five more kinds of boat: a two-deck **state barge** with lit cabins at the quay, a
  lantern-hung **pleasure boat** crossing in front of the gate, a cargo **lighter** loading at the mole, a
  three-masted **sail trawler** in the strait, and **cormorant boats** fishing by the light of a fire basket.
- Raises the street as **timber-framed machiya and plastered storehouses**, each a different width, height,
  front and state of repair. The shopfronts have sliding screens, koshi lattice, noren, benches, water butts
  and signboards; the upper floors have balconies and mushiko windows; the roofs are kawara tile with round
  eave caps, ridge courses and onigawara. The windows are painted with the lattice *in* the light, and some
  show a figure or a shelf behind the paper. Eave shade, splash-back grime and the warm spill round each
  window are worked out once at load and stored per vertex, so they cost nothing per frame, and the whole
  town is one mesh per material per side.
- Draws every chōchin in the port as **one instanced mesh**, swayed and guttered in its own vertex shader off a
  per-instance phase, and lights the paper from the inside — brightest across the belly, dying into the lacquer
  collars, and dimmer at the silhouette than face on, which is what a diffuser lit from within actually does.
  Three draw calls and no per-frame CPU work for the whole street.
- Covers the quay in the things a working port is actually made of — crates and stacks, barrels, coils of rope,
  baskets, drying racks with nets that sag on their own rails, an andon and a signboard on every shopfront,
  onigawara on every ridge, glass floats moored in strings, gulls wheeling on their own circles, and the
  petals the cherries lose lying flat on the tide. All of it merged or instanced by material: four draw calls
  for the cargo, one each for the floats, the gulls and the drift, and nothing at all for the shop lanterns,
  which ride the runs already going out.
- Lights the whole harbour off a prefiltered radiance map generated at load, so stone, tile, lacquer and water
  all have a sky to reflect rather than being lit only where a lamp reaches — and lays a soft contact shadow
  into the water under every mass that stands in it.
- Keeps the image steady while the camera drifts with the cursor:
  - The scene has a **24-bit depth buffer**. Three's default for a render target is 16 bits, too coarse at
    street distance to tell a window from the wall behind it, so lit windows broke up as the camera moved.
  - Each frame is **blended with the previous ones**, reprojected through the depth buffer to where that
    surface was, so lattice, tile ends and cords do not crawl. There is no jitter, so a camera at rest gives a
    still picture. The low-detail path skips this.
  - Nothing solid stands within half a metre of the camera's path, with the cursor at any edge of the screen.
  - When the frame runs slow, the governor gives up multisampling before resolution and an edge filter (FXAA)
    takes over. It then resizes in one measured jump and waits for a sustained trend before changing again.
  - Bloom is capped per pixel, distant sea highlights are filtered, and grain is added after the gamma encode.
- Turns from **night to early morning** at the press of a button, in the header or the menu:
  - The sun stands low in the sky just right of the gate. Shadows come down the harbour toward the viewer, sails
    and lantern paper glow with the light behind them, and the air is gold toward the sun and blue away from it.
    The sky is worked out per direction in a shader, so clouds, roofs and the gate really do pass in front of the disc.
  - The sea carries the sun's glitter from the horizon to the eye, and the gate's reflection, broken by the chop.
  - The lamps, fires, stars and moon go out, and lit windows are read as plain paper and lattice.
  - The hills, their forests and the snow peak are painted a second time in daylight, with a few wild cherries
    in them. That happens only when a visitor first picks morning, a few milliseconds at a time while the night
    is still moving on the screen, so it adds nothing to the first load.
  - The page changes with it: dark text, warm paper panels, and a thin patch of mist behind the reading and nowhere else.
  - The choice is remembered, and is applied before the first paint. The change is one cross-fade over page and
    harbour together where the browser supports view transitions, and immediate where it does not or where
    `prefers-reduced-motion` is set.
- Shows **only the scenery** on request, from the header or the menu. The page, the header and the wordmark in the water
  all go; scrolling still walks the harbour, the view turns a little toward the mouse, and a small bar with day or
  night, pause and the way back hides itself after a few seconds. Escape leaves, and focus returns to the button.
- Renders the hero's **framed view** as a live viewport: a hole punched in the layout, with the harbour drawn into it through its own camera and a scissored viewport.
- Lets the reader **pause the harbour** from the header, the menu or the framed view. Pausing stops the scene's clock and every decorative CSS loop, and stops redrawing while the page is at rest; the camera still follows the scroll. Readers with `prefers-reduced-motion` start paused, and the choice is remembered.
- Draws the **projects as system diagrams**, not screenshots, and opens each into a focus-trapped detail drawer.
- Falls back to a **still harbour** when no hardware GPU is available (`failIfMajorPerformanceCaveat`), so software-rendered machines get a fast, readable page instead of a slideshow.
- Layers editorial typography and alpha-preserving WebP foreground cut-outs over the 3D world, with section-specific fade and blur transitions.
- Includes a full-screen menu (section jumps, résumé, links, copy email, day, motion and scenery controls) with `aria-expanded`, Escape to close, a focus trap and focus restore; a labelled section rail with tooltips; copy-email with a toast; a responsive mobile layout; and a custom cursor that only exists on precise pointers.

## Day and night in the code

`HOUR` in `index.html` holds which of the two it is. Whatever differs between them is registered where it is made,
with `atHour(day => …)` or one of its short forms: `nightOnly(mesh)`, `dayOnly(mesh)`, `dayTint(color, r, g, b)`
and `dayVal(object, key, value)`. The night value is always the one the object was built with, so changing the night
never means touching the day. `applyHour()` runs the list. Lamps are set to nothing rather than removed, because
changing the number of lights would recompile every shader in the scene. `SUN` holds where the disc is seen and,
a little higher and wider, where the light on things comes from.

The page's colours are custom properties on `:root`, overridden in `html[data-time="day"]`.

## How it is made

Minato is a deliberately small static site. `index.html` contains the document structure, CSS, procedural scene construction, scroll choreography, and interaction logic. A vendored Three.js r149 build provides WebGL rendering without a package manager or build step.

Every surface in the harbour is generated into a `<canvas>` at load and uploaded as a texture — granite, coursed walls and flagstones, weathered boards and beams, rope, straw, thatch, sailcloth, vermilion lacquer, kawara tile, lime plaster, namako tile-work, shoji and lattice windows, washi lantern paper, dyed noren, the moon's own disc, the sky at dusk and in the morning, the hills and their forests at both, the cloud deck, and the near-plane cut-outs of grass, stone and blossom. The only bitmaps shipped are the foreground plates the page hangs over the reading.

## Run locally

From the repository root, run:

```bash
python3 -m http.server 4176 --bind 127.0.0.1
```

Then visit [http://127.0.0.1:4176/](http://127.0.0.1:4176/).

There is no build step, environment variable, analytics script, or runtime network dependency. Python is used only to serve the static files locally; any equivalent static server will work.

## Query parameters

Useful while working on the scene:

| Parameter | Effect |
| --- | --- |
| `?shot=0…5` | Park the camera on one chapter's waypoint, fully revealed, for review. |
| `?time=day`, `?time=night` | Open at that hour, whatever was last chosen. |
| `?q=low` | Force the low-detail path (fewer particles and stars, smaller water mesh, no MSAA, no frame blending, no shadows). |
| `?post=0` | Bypass the bloom/grade chain and render straight to the frame. |
| `?shadow=0` | Turn off the shadow map. |
| `?nogl=1` | Simulate a machine with no WebGL and exercise the fallback. |
| `?gl=force` | Skip the software-renderer check and run WebGL anyway. |
| `?hist=0` | Turn off the frame blending, to compare the image with and without it. |
| `?adapt=0` | Pin the resolution governor so it stops trading pixels for frame rate. |

`window.__minato` exposes the rig, world handles, camera and renderer once the harbour is up.

## Project structure

```text
minato/
├── index.html
├── resume.pdf            ← downloaded as B-Neeraj-Kumar-Resume.pdf
├── og-image.jpg          ← 1200×630 social card: the ship logo over the harbour at night
├── favicon.svg           ← a ship whose sails and masts spell BNK
├── apple-touch-icon.png  ← 180×180, the same ship under the moon
├── PROMPT.md
├── README.md
└── minato-assets/
    ├── fonts.css
    ├── three.min.js
    └── foreground/png/
```

## Design and attribution

The harbour is an original design study, built as a companion piece to [Kage](../kage/) and inspired by Japanese port architecture and lantern-lit harbour towns. It is not affiliated with any real town, institution, tourism organisation or game.

The vendored Three.js r149 build retains its MIT license notice and copyright attribution. The subset fonts and the foreground cut-out plates in `minato-assets/` are carried over from the Kage project in this repository and remain under its terms; everything else in the harbour is generated at runtime by the code in `index.html`.
