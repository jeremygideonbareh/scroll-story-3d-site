---
name: scroll-story-3d-site
description: Build a "3D scroll story" client demo site — one Blender-made hero object (a cake, a bouquet, a box, a product) that turns, opens, explodes into labelled parts and re-forms as the visitor scrolls, wrapped in a max-motion GSAP + Lenis + Three.js site made from the client's own Instagram photos, reviewed to a pass mark and published on GitHub Pages. Use when the user asks for a site "like B for Baking", "like Palmo", "with a 3D object that comes apart on scroll", "3D scroll", or "do the usual 3D build for <client>". Works in Claude Code or ChatGPT: everything needed is in this one file. It improves itself — after every build or review round, append to the Lessons log at the bottom.
version: 1.3 (2026-11-29): added oil-motion, hallmark, logo-design and video-shotcraft as companions. 1.2 added the art-direction layer (section 3b) and companion expert skills. 1.1 added render-sequence mode. 1.0 was distilled from the B for Baking (Nov 2026), Robert Junior, Imprint, Lifetouch and Roots builds
---

# 3D Scroll Story Site

The deliverable is always: **a researched, max-motion demo site whose story is told by one 3D object built in Blender, reviewed to a pass mark, live on GitHub Pages, plus a short message the designer can send the client.**

This file is a living playbook. Read it top to bottom before a build. Follow the "Learn" phase at the end of every build and every review round — that is how it gets better each time.

### Companion skills (load these too; they hold the expert craft this file points to)

| Area | Skill | Source |
|---|---|---|
| GSAP (official) | gsap-core, gsap-timeline, gsap-scrolltrigger, gsap-plugins, gsap-utils, gsap-performance | https://github.com/greensock/gsap-skills (skills/<name>/SKILL.md) |
| Blender (Blender Studio practice) | scenario-blender-expert (load first), -animation, -lighting-rendering, -previs-storyboard, -grease-pencil, -geometry-nodes, -texturing-shading, -export | https://github.com/scenario-labs/skills (skills/dcc/blender/<name>/SKILL.md) |
| SVG | svg-animations (paths, morphs, masks, filters); svg-hand-drawn-preview (path-plus-fill "drawing" reveals) | https://github.com/supermemoryai/skills (svg-animations/SKILL.md); https://github.com/shaom/svg-hand-drawn-skill (skills/svg-hand-drawn-preview/SKILL.md) |
| Scroll and pointer frame sequences | oil-motion: compiles frames or video into scroll, pointer or drag-driven web animation, with compression and a timeline manifest (its optional AI frame generation goes through zenmux and needs a key) | https://github.com/oil-oil/oil-motion (SKILL.md at the root) |
| Anti-template design check | hallmark: the floor and gates, browser lint at 8 widths; use `/hallmark audit <path>` before a review round | https://github.com/Nutlope/hallmark (skills/hallmark/SKILL.md) |
| Client logos | logo-design: brief → SVG logo → tests → favicon set and brand guide, for clients without a vector logo | https://github.com/kaankiziltug/logo-design-skill (skills/logo-design/SKILL.md) |
| Pitch promo video | video-shotcraft: a 20–40 s Remotion promo made from the live demo's real pages, to send with the client message | https://github.com/Vincentwei1021/video-shotcraft (SKILL.md at the root) |
| 2D motion art (Disney's 12 principles) | creative-director, motion-designer, emotional-narrative, timing-mastery, rhythm-pacing, scroll-animations, transition-sequences | https://github.com/dylantarre/animation-principles (skills/<group>/<name>/SKILL.md) |

In Claude Code they are installed in `~/.claude/skills/`. An AI that can fetch URLs reads them from raw.githubusercontent.com on the `main` branch.

---

## 0. Defaults (use unless the user says otherwise)

| Setting | Default |
|---|---|
| Motion | MAX, on for every device, including OS "Reduce Motion" (the user's own iPhone has it on and asked for this). Footer "Motion: On/Off" switch in localStorage is the only off switch. |
| Story | One hero object in Blender carries 4 beats: whole → opens → explodes with labels → re-forms and exits |
| Reference | One award-calibre site picked by the user (Palmo-style proven). Borrow traits only, never assets or code. |
| Stack | Static site, no build step: `index.html`, `css/style.css`, `js/main.js`, `js/scene.js`, `/vendor` (self-hosted GSAP 3.13 + ScrollTrigger (+MotionPathPlugin), Lenis 1.1.20, three r160 via import map, GLTFLoader + DRACOLoader + Draco decoder) |
| Photos | The client's Instagram, 20–30 images, WebP ≤1800px plus a `-s` ≤700px version for phones, credited as demo preview |
| Ordering | WhatsApp enquiry tray (pre-written message) + mobile WhatsApp/Call bar |
| Reviews | Independent reviewer, score /10, pass mark **8.5**, at most 2 extra rounds after round 1 |
| Publish | Public GitHub repo `<client>-shillong` (or `<client>-<city>`), Pages from `main` root, `.nojekyll` |
| Hand-off | Live link + review scores + client-confirm list + a WhatsApp message draft with portfolio links (robertjunior.in, savorbydee.in, meghalayamun.in, aidenstore.in) |

---

## 1. Research the client (30–60 min)

Goal: real facts and real photos so the demo feels like *their* site.

1. **Instagram** (`instagram.com/<handle>`):
   - Logged out, the profile shows 12–24 posts. Read the bio, follower count, highlights names (they are the client's own menu: "Hampers", "Pop-Up", "Bloom Notes"…), and the Maps / link-in-bio.
   - Each post page `/p/<code>/` logged out still exposes the full-size image (`main img` with `naturalWidth > 1000`) and the caption in `meta[property="og:description"]`. Collect caption, date, likes.
   - Make a contact sheet of the grid and LOOK at it: background (black? marble?), wrapping, props, watermark/monogram, the colours they repeat. These become the site's palette and art direction.
   - Zoom into logos and signage for exact spelling and taglines.
2. **Google Maps**: rating + review count, address, hours, phone, review themes (good and bad — bad ones tell you what the site must fix).
3. **Write `research.md`**: facts table, products/services (from highlights + captions), voice (their caption style, emoji, scripture or taglines), photo inventory (file → what it shows → where it will be used), **gaps to confirm with the client** (phone/WhatsApp, prices, delivery fee & area, lead times, hours, claims like "100% eggless").
4. Privacy: no photos of identifiable customers or children; no customer names from captions.

## 2. Inspiration (15 min)

- Show the user 4–6 references (Awwwards SOTD/inspiration, the client's industry first), each with the 3–5 traits worth borrowing. Let them pick (or they already did).
- Proven pattern to fall back on — **Palmo-style 3D object story**: counting preloader on a dark/brand field → giant headline beside one 3D object → object splits open with orbiting stat badges → exploded view with handwritten labels + a progress bar → scalloped/shaped section edges → statement with highlighted word chips → product grid with "+" buttons → polaroid collage → hand-drawn arrows and notes.
- Don't repeat a reference already used for a client in the same city unless asked (track which in the Lessons log).

## 3. Art direction — write `DIRECTION.md` before any code

- **Visual thesis** in one line, rooted in something true about the client (B for Baking: "Love at first bite, built layer by layer").
- **The hero object and its 4 beats** (table: section → scroll length → what the object does → what text says).
- **Tokens**: 4–6 colours (one pulled from their logo/branding), 3 fonts max (display serif with character + handwritten/script accent + clean sans for UI).
- **Section list** with one sentence each and the motion that section owns.
- **Honesty list**: what is real (photos, captions), what is made (3D, AI images — label them), what must be confirmed.

### 3b. Make it feel artistic (not templated)
Write an **art-direction table** in DIRECTION.md: one row per layer, each with a named artistic reference and the companion skill that delivers it.
- **An art-historical anchor** that is true to the client's photos (a Dutch still life for flowers on black, a patisserie window for cakes, an editorial print for studios). It decides the light, palette and composition.
- **Light like a painter** (scenario-blender-lighting-rendering): value separation first (check desaturated), darken the set before brightening the subject, a large soft key, the rim on the key side, every light motivated. Grade in AgX with exposure in the view transform, coloured shadows (never grey), bloom only on metals, a soft vignette and 2% grain.
- **Mix media on purpose**: rendered 3D + **line art** (Grease Pencil Line Art on the meshes, or SVG strokes) + the client's **real photos**. Use line-to-life transitions (a gold line drawing blooms into the render) and match cuts to photos.
- **Hand-made type moments**: script words are written on stroke by stroke (svg-hand-drawn-preview: path first, then fill), never just faded in. Labels styled after a period source (botanical plates, recipe cards, film credits).
- **Act the motion** (scenario-blender-animation, timing-mastery): anticipation before every accent, follow-through after, arcs for every travel, overshoot and settle, snaps authored in 2–3 frames, overlap with staggered starts, odd-frame keys.
- **Design the rhythm** (rhythm-pacing, emotional-narrative): draw an energy curve across the scroll (calm → accent → flow → crescendo → hush → resolution). Calm beats breathe; accents snap.
- **One lens, eye height for emotion** (scenario-blender-previs-storyboard): write the beats-of-information list first (one fact per beat); after each move the eye must find one thing.
- **Previs before polish**: block in grey, render a Workbench animatic at low resolution, drop it into the real scroll player, and fix the timing *in the browser* before materials and lighting.
- **Page texture**: subtle paper grain, fine rules, shaped section edges, generous negative space.

### Colour rule
No colour flashes. Don't toggle section backgrounds at trigger points and don't alternate hard dark/light. Either keep sections in one family of similar lightness, or interpolate `body` background from scroll across a ~0.55vh blend zone. Scalloped/shaped section edges (SVG mask on the section top) make transitions feel designed instead of abrupt.

---

## 4. The Blender asset (the heart of the build)

The object is built so the web page can move its parts by **name**. Plan the parts from the story beats, not the other way round.

### 4.1 Modelling rules
- **1 Blender unit ≈ 10 cm**, object sits on the origin, base at y = 0 (Blender z = 0), facing −Y (front).
- **Every moving part is its own object**, origin set to where it should pivot (a lid: back hinge edge; a petal/sheet: its base edge; a cake wedge: the centre axis).
- **Naming convention** = the JS contract. Prefix by role, number in order of animation:
  `L1_body, L1_wedge … L5_wedge` (layers), `Top_*`, `Deco_*`, `Drip_*`, `Shell_*` (cake);
  `Wrap_01…Wrap_06`, `Ribbon_Bow`, `Ribbon_Tail_L/R`, `Flower_Rose_01…`, `Flower_Lily_01…`, `Filler_Gyp_*`, `Leaf_*`, `Stem_*`, `Card_Note`, `Box_Base`, `Box_Lid` (bouquet/box).
  Write the list into DIRECTION.md; JS matches with regex (`/^Wrap_/`, `/_wedge$/`).
- **Material names are also a contract** (`Sponge`, `Frosting`, `GoldLeaf`, `Paper_Blush`, `Velvet_Burgundy`, `Gold_Foil`, `Petal_Pink`…). The web swaps them for richer three.js materials by name.
- **Shape keys** for bends/unfolds (paper opening, ribbon untying): export as glTF morph targets; drive `mesh.morphTargetInfluences[i]` from scroll. Keep the basis = the "closed" pose.
- **Repeated items** (roses, gypsophila sprigs, leaves): model one, link-duplicate (Alt+D) so they share mesh data → the exporter writes one mesh; or merge all small fillers into one object per type.
- **Budget**: whole asset ≤ 120k triangles; any single flower ≤ 3k; ≤ 40 separate objects that move (merge everything static). GLB ≤ 1.5 MB before compression, **≤ 600 KB after Draco**. Textures: none, or one 1K WebP per material family.
- **No UVs?** Fine. Use object-space noise in the shader (see 5.4). If you do texture (logo decal on a card/box), UV-unwrap only that object.
- **Look**: real-world references beside you (the client's photos). Soft bevels on every hard edge (Bevel modifier, 2 segments, applied). Avoid perfect symmetry — rotate each duplicate a few degrees, vary scale ±8%.

### 4.2 Export (glTF 2.0)
`File → Export → glTF 2.0`: Format **glTF Binary (.glb)**, Include: Selected Objects (no cameras/lights), Transform: **+Y Up**, Data: Mesh → **Apply Modifiers ✔**, UVs ✔, Normals ✔, Vertex colours off; **Shape Keys ✔** (if used); Materials: Export; Compression: **Draco ✔ level 6**, position quantisation 14, normal 10. Name it `assets/3d/<object>.glb`.

Also render a **poster**: Eevee, transparent film, 1600px, the hero camera angle → `assets/3d/<object>-poster.webp` (used for Motion Off, no-WebGL and while loading).

### 4.3 If you are an AI without direct Blender access
Write complete `bpy` scripts the user pastes into Blender's **Scripting** tab and runs. Rules:
- One script per stage (base shapes → details → materials → shape keys → export), each idempotent (deletes and rebuilds its own collection).
- Look shader nodes up by type, not name: `next(n for n in mat.node_tree.nodes if n.type == 'BSDF_PRINCIPLED')`.
- Use `bpy.data` for creation where possible; when using `bpy.ops`, set active object and selection explicitly first.
- End every script by printing a summary (object names, triangle counts, total).
- Ask the user for a viewport screenshot after each stage and correct from what you see. Never claim it "looks great" without seeing it.

### 4.4 Choose the mode before modelling

| The story needs… | Mode |
|---|---|
| An object that opens, explodes and re-forms (rigid parts), plus live interaction with the object | **Real-time GLB** in Three.js (sections 4.1–4.2, 5.2–5.5). Example: the B for Baking cake |
| Process or action: cutting, folding, pouring, wrapping, cloth, liquids, many moving pieces, a continuous camera move | **Render sequence** (4.5): Blender renders frames that scroll scrubs on a canvas. Example: the Bloom Box florist story |
| Characters or hands | Don't model hands by script; they look uncanny. Imply the person with tools moving by themselves, use the client's real photos of hands, or draw hands as SVG line art over the render |
| A light, illustrative brand, or a very small page weight | **Full SVG** + GSAP (DrawSVG-style strokes, MorphSVG and MotionPath are all free in GSAP 3.13) |

Compare the options on: story fit, wow, smoothness, phone performance, weight, feasibility for whoever builds it, interactivity, and match with the client's photos. Show the user the table and recommend one.

### 4.5 Render-sequence mode (Apple-style scroll film)
- **Lock the timeline first**: e.g. 288 frames at 24 fps (12 s). Write the beat → frame ranges into DIRECTION.md before modelling.
- **One continuous camera move, no cuts.** Each beat starts before the previous one ends (overlapping Bezier F-curves). Something moves at least every 10% of the frames (dust, petals, a breathing ±2° turn).
- Render **1080×1080, centre-safe** (the subject stays in the central 60%), so one set covers landscape and portrait with canvas cover-fit. Eevee with motion blur (shutter .5), soft depth of field, AgX colour. PNG → WebP q72: desktop all frames at 1080 (≤ 35 KB each), phone every other frame at 720 (≤ 18 KB each).
- Shape keys with overshoot (0 → 1.04 → 1) for paper and fabric folding are more predictable than cloth simulation. Use cloth only if the shape key looks stiff.
- **Match cut to a real photo** at the end: overlay the client's photo on the camera view at 50% and align the angle, tilt, size and black background, then crossfade on the web. The render is the promise; their photo is the proof.
- **Export 2D anchor points**: a script projects named empties with `bpy_extras.object_utils.world_to_camera_view` for every frame → `story-points.json`. The SVG overlay (cut lines, arrows, labels) follows the rendered objects exactly.
- Pre-render variants for interaction (e.g. the final pose in 5 wrap colours) and crossfade between them.

---

## 5. The web build

### 5.1 Files
```
index.html            sections in story order, all text real, initial hidden states only under html.js
css/style.css         tokens at top, one section per block, mobile at the end
js/main.js            Lenis, loader, ScrollTriggers, section motion, tray, nav
js/scene.js           Three.js: loads the GLB, owns the one fixed canvas, reads P every frame
vendor/               gsap, ScrollTrigger, MotionPathPlugin, lenis, three (module + addons), draco decoder
assets/3d, assets/img, assets/video
```

### 5.2 The one rule that makes 3D scroll work: a shared progress object
`main.js` owns `const P = { intro:0, hero:0, open:0, explode:0, gather:0, exit:0 }`. ScrollTriggers only write numbers into it:
```js
ScrollTrigger.create({ trigger:'#open', start:'top top', end:'bottom bottom', onUpdate:s=>{ P.open = s.progress; } });
```
`scene.js` reads `P` every frame and computes the whole pose from it with `smooth(a,b,v)` windows. **No GSAP tween ever touches a 3D object** — so nothing fights, scrubbing backwards always works, and resize can't desync.
```js
const clamp=(v,a=0,b=1)=>Math.min(b,Math.max(a,v));
const smooth=(a,b,v)=>{const t=clamp((v-a)/(b-a));return t*t*(3-2*t);};
// inside render(): const o = smooth(.1,.6,P.open); wrap[i].morphTargetInfluences[0] = smooth(.1+i*.08,.4+i*.08,P.open);
```
Ease the actual displayed state toward the target each frame (`state.x += (target.x-state.x)*0.12`) for silk.

### 5.3 Sections
- Pinned 3D chapters are tall sections with a `position:sticky; top:0; height:100vh` child (not GSAP pin): `.open{height:240vh}`, `.explode{height:300vh}`. Use ≤ 300vh per chapter — reviewers flag dead zones.
- **Every 10% of scroll must change something.** Overlap the fades between chapters (title out at .9, next kicker in from 0). Fill empty halves of the screen (an active-label caption, a note, a number).
- **Text never collides with the object**: lay chapter titles in corners (line 1 top-left, line 2 bottom-right), keep the object centred, and on mobile drop the object lower/smaller.
- Orbiting badges that pass in front of AND behind the object: two fixed layers, one under the canvas (z 2) and one over it (z 4); move each badge between them by its depth (`sin(angle) > 0`).
- Labels for exploded parts: project the part's world position to screen each frame (`v.project(camera)`), compute bounding boxes once, update `root.updateMatrixWorld()` once per frame, show one active label at a time as a chip and a large caption in the empty half.
- The object needs an **ending**: re-form and fly off along a path that clears the headline (fade the headline out first: `1 - smooth(0,.35,P.exit)`), or drop into a box/plate and leave with it.

### 5.4 Making the 3D look expensive (round-2 reviews always hit this)
- `renderer.toneMapping = ACESFilmicToneMapping; toneMappingExposure ≈ 1.1`; `outputColorSpace = SRGBColorSpace`.
- Environment: `PMREMGenerator.fromScene(new RoomEnvironment(), 0.04)` + a warm key light, a tinted rim light, a hemisphere fill.
- Soft contact shadow: a radial-gradient CanvasTexture on a plane under the object.
- Swap materials by name to `MeshPhysicalMaterial`: sheen for fabric/velvet/petals/frosting, clearcoat for glossy (jam, satin ribbon, cellophane), metalness 1 + roughness .25 + slight emissive for gold foil/leaf. Paper: roughness .8, `side: DoubleSide`, light `transmission` or `thickness` only on desktop.
- Object-space noise via `onBeforeCompile` (no UVs needed) for crumb, paper fibre, velvet, petal veins:
```js
mat.onBeforeCompile = sh => {
  sh.vertexShader = sh.vertexShader.replace('#include <common>','#include <common>\nvarying vec3 vObjP;')
    .replace('#include <begin_vertex>','#include <begin_vertex>\nvObjP = position;');
  sh.fragmentShader = sh.fragmentShader.replace('#include <common>',`#include <common>
varying vec3 vObjP;
float h3(vec3 p){p=fract(p*.3183099+.1);p*=17.;return fract(p.x*p.y*p.z*(p.x+p.y+p.z));}
float n3(vec3 x){vec3 i=floor(x),f=fract(x);f=f*f*(3.-2.*f);return mix(mix(mix(h3(i),h3(i+vec3(1,0,0)),f.x),mix(h3(i+vec3(0,1,0)),h3(i+vec3(1,1,0)),f.x),f.y),mix(mix(h3(i+vec3(0,0,1)),h3(i+vec3(1,0,1)),f.x),mix(h3(i+vec3(0,1,1)),h3(i+vec3(1,1,1)),f.x),f.y),f.z);}`)
    .replace('#include <color_fragment>',`#include <color_fragment>
float c = n3(vObjP*38.)*.6 + n3(vObjP*90.)*.4; diffuseColor.rgb *= .8 + .3*c;`);
};
```
  Write shader strings with real newlines in template literals (escaped `\n` written through editors can double up).
- Small decorations (gold flakes, glitter) read as "dirt" if they float: make them flat, metallic, sitting on surfaces, and bigger than you think.

### 5.5 Loader and boot (fast)
- Start the loader animation and `import('./scene.js')` **in parallel**; minimum hold 600 ms; failsafe 2.4 s touch / 3 s desktop; exit ≤ 1.3 s total.
- `<link rel="modulepreload">` for three, GLTFLoader, DRACOLoader, BufferGeometryUtils; `<link rel="preload" as="fetch" crossorigin>` for `draco_wasm_wrapper.js` and `draco_decoder.wasm`.
- After the GLB loads: `renderer.compileAsync(scene, camera)` before declaring ready (no shader-compile stall on first scroll).
- If the scene isn't ready when the loader leaves, fade the canvas in when it is.
- Fonts: `<link rel="preload" as="style" onload="this.rel='stylesheet'">` + `<noscript>` fallback.
- Images below the fold `loading="lazy" decoding="async"`.

### 5.5b Canvas sequence player (render-sequence mode)
- One tall section (≈ 700vh desktop, 520vh phone) with a sticky full-screen `<canvas>` and an SVG overlay (`viewBox="0 0 1 1" preserveAspectRatio="xMidYMid slice"`).
- A ScrollTrigger writes `P.story` (0–1). `target = P.story * (n - 1)`; each frame `cur += (target - cur) * 0.18`. Draw frame `floor(cur)` at alpha 1 and the next frame at alpha `frac` for sub-frame smoothness. Redraw only when `cur` changes by more than 0.01.
- Load frames progressively: every 8th, then every 4th, then every 2nd, then the rest, using `createImageBitmap` (decodes off the main thread). Always draw the nearest loaded frame, so the canvas is never blank. The loader exits after the first 24 key frames, not all of them.
- Cover-fit maths on the canvas, DPR ≤ 1.5, phone set chosen by `matchMedia('(max-width: 760px), (pointer: coarse)')`.
- Captions, SVG strokes and the photo crossfade all read `P.story` through `smooth(a,b,v)` windows that overlap by about 10%.
- Hand off to the next section with a FLIP (the last image flies into its slot in the next section) on an unchanged background colour.
- Budget: desktop ≤ 10 MB streamed, phone ≤ 3 MB; no WebGL, so phones scrub at 50+ fps.

### 5.6 Interaction and conversion
- Enquiry tray (`role="dialog"`, `aria-labelledby`, focus first field on open, Esc closes and returns focus) that builds a WhatsApp message: items + date + notes. Date `min` = tomorrow from **local** date parts (not `toISOString()`, which is UTC and allows "today" after midnight IST).
- "+" buttons fly a dot into the tray. Tray chip shows only when count > 0 ("Enquiry (2)"); when empty, show a small "Order" pill so there is always a CTA after the nav hides.
- Mobile: bottom bar with WhatsApp + Call, hidden while the footer is in view.
- If the client has a customisable product (wrap colour, cake flavour, box), let the 3D object preview the choice live (material colour lerp) — the most memorable interaction you can add.

---

## 6. Motion inventory (pick what serves the story; 15+ distinct authored motions)

Global (both modes): counting loader tied to the concept · curtain/shaped wipe exit · custom cursor (start hidden until first pointermove; fine pointers only) · magnetic CTAs · nav hide-on-scroll-down/solid-after-60px.
Vertical: word-split headline reveal (`yPercent:115→0`, stagger .05, `expo.out`) · clip-path image reveals with inner parallax · statement words scrubbed `opacity .14→1` with tilted highlight chips (animate chip opacity/y and a pseudo-element background `scaleX`, NOT `scale` on inline-blocks — it opens gaps in the text) · SVG doodles drawing in · counters · polaroids flying into a fanned stack · MotionPath item (a scooter, a petal, a bee) along a dashed route · footer giant letters rising + tap-to-scatter physics (stop the canvas when everything has settled).
Horizontal: pinned horizontal photo track with per-card swing/parallax (measure card positions ONCE per refresh, never per frame) · one hero ticker at most.
3D: the 4 beats above + pointer parallax on desktop + slow idle turn.

**User taste notes (learned):** the user removed the italic text marquee/carousel inside the photo wall ("remove the text carousel… it's laggy"). Don't add text marquees inside photo sections; one small hero ticker is the maximum.

---

## 7. Mobile and touch (do all of these)

- Add `html.touch` early when `(pointer: coarse)`. Key **both CSS and JS** off the same flag (a tablet-width touch device once got a 4,000px dead zone because JS skipped the pin but CSS still kept the tall section).
- Touch: no pins except unavoidable ones; horizontal tracks become native swipe rows (`overflow-x:auto; scroll-snap-type:x mandatory`), with explicit card widths (Safari sizes `max-content` rows from natural image widths → empty drifting rows).
- `ScrollTrigger.config({ ignoreMobileResize:true })`; Lenis `syncTouch:false`; canvas DPR ≤ 1 on coarse pointers, ≤ 1.5 desktop; no MSAA on coarse; skip the costliest material lobe (sheen) on phones; ignore height-only resizes < 160px (address bar) so the canvas isn't reallocated while scrolling.
- `html, body { overflow-x: clip }` and clip any section with flying elements — otherwise the mobile layout viewport grows wider than the screen and the burger drifts off.
- Only the most visible reel video plays on phones (IntersectionObserver with thresholds, highest ratio wins). Reels: 360×640, 24 fps, CRF 27, `+faststart`.
- Bottom-fixed UI (progress bars, badges) sits above the mobile WhatsApp bar: `bottom: calc(7vh + 4.6rem)`.

---

## 8. Performance budget (check before every review)

| Metric | Target |
|---|---|
| Laptop loader gone (warm) | ≤ 3 s |
| Phone loader gone (4× CPU throttle) | ≤ 5 s |
| Laptop scroll | 60 fps+, ≤ 3 frames > 34 ms per full scroll |
| Throttled phone scroll | ≥ 30 fps |
| GLB (Draco) | ≤ 600 KB |
| Total video | ≤ 2.5 MB |

Per-frame code rules (these caused the lag in B for Baking):
- Never call `getBoundingClientRect`/`offsetHeight` inside a ticker. Measure on init + `ScrollTrigger.addEventListener('refresh', measure)`.
- Never read `innerWidth`/`innerHeight` after style writes in a frame — cache `VW/VH` on `resize`.
- Tickers early-return when their section is off-screen, and when returning they **reset what they show once** (flag), not every frame.
- Write `textContent` only when the value changes.
- Pause looping tweens and canvases outside their section (`ScrollTrigger onToggle → tween.paused(!active)`).
- No `backdrop-filter` over the WebGL canvas (recomputed every frame) — use a solid 96% background.
- Dirty-check the horizontal track: skip the frame if `|x − lastX| < 0.1`.
- First-ever visit stutters a little while the GPU compiles/rasterises; Chrome caches it. Measure warm runs when comparing.

---

## 9. Bugs that bit before (symptom → cause → fix)

| Symptom | Cause | Fix |
|---|---|---|
| Nav never appears | GSAP `.from()` on an element that also has a CSS `transform` transition bakes the mid-transition transform | Animate an inner wrapper (`.nav__inner`); leave hide/show to CSS `translate` on the outer |
| Elements stuck offset in prod only | GSAP folds CSS `translate(-50%,-50%)` differently in builds | Centre with `left/top: calc()` instead |
| Badges never pass in front of the object | `position: sticky`/z-index stacking contexts | Two fixed layers either side of the canvas |
| Section colours wrong after a pin | Theme/active-link triggers created before the pinned section | Create them after all pins |
| Page wider than phone screen | Flying polaroids overflow with `overflow: visible` | `html{overflow-x:clip}` + clip the section on mobile |
| Drawer links focusable while hidden | `.drawer{display:flex}` overrides `[hidden]` | `.drawer[hidden]{display:none}` |
| "+" icon renders as "⊣" | Absolute pseudo-element with no offsets | `::after{left:0;top:0}` |
| Loader monogram reads as ♂ | Circle + diagonal stroke | Check every icon/monogram for unintended symbols |
| Assets 404 on GitHub Pages | Absolute paths `/img/…` | Always relative `img/…`, also inside JS strings |
| `git push` hangs on image-heavy repos | HTTP/2 on this machine | `git config http.version HTTP/1.1`, push images in batches |
| Push/Pages 403 | Default gh account is a fine-grained PAT | `GH_TOKEN="$(gh auth token --user jeremygideonbareh)" git -c credential.helper= -c 'credential.helper=!gh auth git-credential' push` |
| Animations look "broken" on the designer's PC | That machine reports reduced motion / the preview pane pauses rAF | Verify in headless Playwright with `reducedMotion:'no-preference'` and real GPU flags |

---

## 10. Verify (before spending a review round)

Headless Chromium (Playwright) at 1440×900 and 390×844 (`isMobile, hasTouch`), `reducedMotion:'no-preference'`, flags `--use-angle=d3d11 --enable-gpu --ignore-gpu-blocklist` (without them you get SwiftShader and fake-slow numbers).
- Screenshot every section at 0/30/60/90% of its scroll; build contact sheets; LOOK at every frame for collisions, dead frames, overflow.
- Console: zero page errors and failed requests.
- Perf: Long Animation Frame observer while wheel-scrolling; CDP `Emulation.setCPUThrottlingRate 4` for the phone.
- Tab through the page: visible focus, no invisible focus targets.
- Tablet 1024×768 touch: every horizontal section reachable.

If you cannot run code (e.g. ChatGPT without tools): give the user the exact checklist above and ask for screenshots of each section on laptop and phone; review from those.

## 11. Review loop

Reviewer scores /10 with sub-scores: visual design & type, motion quality, scroll storytelling, 3D integration, brand fit, mobile, conversion, performance & accessibility. Prioritised fix list: Blocking/High → Medium → Polish, each with evidence.
- Push to Pages before each review (review the live URL).
- Below the pass mark: fix all High + Medium, re-verify, re-review. Max 2 extra rounds; then ship and report honestly what held it back.
- Report every round's score to the user — never round up.
- Typical trajectory so far: round 1 ≈ 6.5 (broken basics: nav, overflow, tablet), round 2 ≈ 7.6 (3D craft, hand-offs, dead frames). **Pre-empt both**: run section 9's table and section 5.3/5.4's rules before round 1.

## 12. Publish and hand back

```bash
git init && git add -A && git commit -m "Build <Client> 3D scroll story site"
gh repo create <client>-<city> --public --source=. --push
gh api -X POST repos/<owner>/<repo>/pages -f "source[branch]=main" -f "source[path]=/"
gh api repos/<owner>/<repo>/pages/builds/latest --jq .status   # until "built"
```
Then load the live URL once in headless Chrome (no errors, loader clears). Hand back: live link first, concept in a sentence, the 3D beats, review scores per round, what's demo-only, client-confirm list, and a WhatsApp message draft (warm, short, references the earlier call, asks for thoughts and a time to discuss details, lists portfolio links with names).

Honesty: no invented reviews, stats, prices or phone numbers. Credit Instagram photos as demo preview. Label AI-generated images. Never call it "award-winning".

---

## 13. Learn — run this after EVERY build and EVERY review round

1. Append an entry to the **Lessons log** below: date, client, phase, score (if a review), what broke, root cause, the fix, and the rule that would have prevented it.
2. If a lesson appears **twice**, promote it into the right section above (Bugs table, Mobile, Performance, Dos/Don'ts) and mark the log entry "promoted".
3. Record any taste feedback from the user verbatim in "User taste notes" (section 6) — the user's preferences beat any reviewer.
4. Update the scoreboard. Bump the version line in the header (1.0 → 1.1 …).
5. If you are ChatGPT: output the full updated file so the user can save it. If you are Claude Code: edit this file in place (`~/.claude/skills/scroll-story-3d-site/SKILL.md`).

### Dos and Don'ts (quick list)
DO: one object, one story · names as contract · P-object driving 3D · corner titles · fill empty halves · overlap chapter fades · real photos everywhere · WhatsApp tray · measure once · cache viewport · compileAsync · self-host libs · relative paths · test tablet touch · ask for screenshots when you can't see.
DON'T: GSAP tweens on 3D objects · text marquees inside photo walls · backdrop-filter over canvas · per-frame layout reads · CSS transform transitions on GSAP-animated elements · floating confetti-like decorations · invented facts · `toISOString()` for local dates · sections longer than 300vh with nothing changing.

### Scoreboard
| Date | Client | Reference | 3D | R1 | R2 | R3 | Notes |
|---|---|---|---|---|---|---|---|
| 2026-09-24 | Robert Junior Pâtisserie | Palmo + Délice | Blender | – | – | – | Palmo first half, Délice second half; user loved it |
| 2026-11-18 | Imprint Studio | – | – | 6.5 | 7.3 | – | Short-phone collisions, pinned-strip on URL bar hide |
| 2026-11-23 | The Roots Shillong | – | – | 7.0 | 7.6 | – | Logo loader, touch reels |
| 2026-11-25 | B for Baking | Palmo | Blender cake (Draco 220 KB) | 6.5 | 7.6 | – | Then perf pass: laptop loader 4.5–7.7 s → 2.6 s; marquee removed at user request |
| 2026-11-28 | Bloom Box Shillong | Palmo pattern → florist process film | Blender render sequence (planned, ChatGPT build) | – | – | – | Cut → gather → wrap → match cut to her real photo |

### Lessons log (append newest at the bottom)
- 2026-11-25 · B for Baking · R1 6.5 · Nav invisible (GSAP .from + CSS transform transition) → inner wrapper. **Promoted** (Bugs).
- 2026-11-25 · B for Baking · R1 · Mobile page 466px wide from flying polaroids → `overflow-x:clip`. **Promoted** (Mobile).
- 2026-11-25 · B for Baking · R1 · Tablet touch dead zone: JS and CSS used different "mobile" tests → one `html.touch` flag. **Promoted** (Mobile).
- 2026-11-25 · B for Baking · R1 · Text collided with the cake; badges stuck behind → corner titles, two fixed badge layers. **Promoted** (5.3).
- 2026-11-25 · B for Baking · R2 7.6 · 3D looked CG-flat; gold flakes read as dirt → physical materials, object-space noise, flat metallic decorations. **Promoted** (5.4).
- 2026-11-25 · B for Baking · R2 · Cake exit flew across the headline; dead frames between chapters → fade headline first, overlap fades. **Promoted** (5.3).
- 2026-11-25 · B for Baking · Perf · Laggy: per-frame getBoundingClientRect on 13 cards, innerWidth reads after writes, backdrop-filter over canvas, loader waited for three.js serially → measure once, cache VW/VH, solid nav, parallel boot. **Promoted** (8, 5.5).
- 2026-11-25 · B for Baking · Taste · User: "remove the text carousel and make it load faster… it's laggy" → no marquees inside photo walls. **Promoted** (6).
- 2026-11-28 · Bloom Box · Plan · The user wanted a process story (florist cuts stems → wraps → hands over), not an exploding object. Real-time shape keys can't sell paper wrapping, and scripted 3D hands look uncanny → render-sequence mode with an SVG overlay and a match cut to the client's real hand-held photo. **Promoted** (4.4, 4.5, 5.5b).
- 2026-11-28 · Bloom Box · Taste · The user asked for it to "feel artistic" → art-historical anchor (Dutch still life), painterly light, line-to-life opening, written-on script, botanical labels, an energy curve, previs-first animatic; installed companion expert skills (GSAP official, scenario-labs Blender, SVG, animation principles). **Promoted** (3b, companion skills).
- 2026-11-29 · Toolkit · Vetted and installed four more companions from a 25-skill roundup: oil-motion (frame sequences on scroll), hallmark (anti-template audit), logo-design (vector logos), video-shotcraft (promo video for the pitch). Skipped YouTube, game and deck tools as off-scope.
- 2026-11-28 · Bloom Box · Taste · The user asked for every scene to connect with smooth transitions → one continuous camera, overlapping beats, overlapping captions, a match cut, FLIP into the next section, and a constant background. Added to 4.5 and 5.5b.
