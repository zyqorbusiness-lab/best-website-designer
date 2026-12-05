# Zyqor Studio portfolio V5 — STUDY (Child A, 2026-12-05)

Study only. No site code was written or changed. Sources read on disk
2026-12-05:

- Owner source: `~/workspace/zyqor-portfolio-source/zyqor-portfolio-source/`
  (GitHub release `zyqorbusiness-lab/best-website-designer`
  `source-2026-12-05`, 144 MB, 1942 files per handoff; `site/` = 102 MB,
  880 files, measured with `du`/`find`).
- V4: `~/workspace/zyqor-studio-portfolio-v4/` (`SPEC.md`, `QA-REPORT.md`,
  `styles.css`, `main.js`, `qa-run.mjs`, `assets/3d/`).
- Beast repo: `~/workspace/custom-skills/beast-website-builder/`
  (`docs/owner-rules.md`, `docs/quality-gate.md`,
  `docs/website-references-500/pattern-synthesis.md`, `docs/taste-profile/`,
  `components/` ×28).

Gravitas note: everything below is grounded in files actually read.
Where a claim could not be verified from disk (live URLs, fps, real
devices), it is labelled **not verified**. No script from the owner
source was run. `tools/join-parts.mjs` was read first, per task; it was
**not** executed (see §9 — four GLBs are still in parts).

House rules respected: static files + Node ≥22, no paid deps.

---

## 1. What the owner's site actually is (two scroll stories, not one)

The live portfolio (`https://zyqor-portfolio.vercel.app`, canonical in
`site/index.html:23`) is **two pinned scroll stories back-to-back**,
then six numbered sections:

| Order | Block | DOM | Engine | Scroll length |
|---|---|---|---|---|
| 0 | Loader `#ld` | `index.html:42` | `app.js` + `fx.js` counter | — (min 0.9 s, cap 4.5 s) |
| 1 | **Intro flight** `#world` | `index.html:45` (empty section; engine builds DOM) | `scrub-engine.js` + `config-desktop.js` / `m/config-mobile.js` | 3 scenes ≈ 4.2 vh + crossfades (see §2) |
| 2 | **Worlds** `#worlds` `.wd` | `index.html:47–~95` | `js/worlds.js` (three.js ESM) | `height:760vh`, sticky pin (`worlds.css`) |
| 3 | Marquee `.mq.dk` | after Worlds | `fx.js` velocity marquee (desktop) / CSS (phone) | 1 band |
| 4 | (01) Selected work `#work` `.hs` | horizontal pinned gallery (desktop >1000 px) | `fx.js` ScrollTrigger + CSS sticky | track width − viewport |
| 5 | (02) Real projects `#real` | 3 cards | `app.js` lazy clips | — |
| 6 | (03) The Lab `#lab` | 13 cards → `lab/*/` | — | — |
| 7 | (04) About `#about` | portrait + Design/Build/Launch rows | — | — |
| 8 | (05) Pricing `#pricing` | 3 tiers | — | — |
| 9 | (06) Contact `#contact` `.contact.fin` | WebGL aurora (desktop) / CSS aurora (phone) | `fx.js` / `fx-m.js` | — |
| 10 | (07) Studio index + footer `.ft` + `.bigmark` | links to `process/`, `services/`, `color/`, `studio/type/`, `studio/case/`, `lab/` | `fx.js` bigmark rise | — |

Owner-rules §4 names the standard as "5-world scroll hero, numbered
sections (01)–(06)". The code's reality is intro (3 scenes) **+**
Worlds (5 chapters) **+** (01)–(06) **+** (07) studio index. V5 must
decide explicitly whether the intro stays (SPEC §1 does: it stays,
tightened — it is his signature and its clips are real).

Header nav (`index.html:43`): Worlds · Work · Real · Lab · About ·
Pricing · Services (`services/`) · [Start a project → `#contact`].
Skip link → `#work`. JSON-LD Person: Sujon Hoque, West Bengal IN,
email `zyqorbusiness@gmail.com`, Instagram `yoo_zyqor` (see §7 for
the `@zyqor_og` discrepancy in `docs/PROJECTS.md`).

### CSS/JS load order (desktop, `index.html:31–36, 213–223`)

CSS: `site.css` → `fx.css` → `worlds.css` → `edit.css` →
`sections.css` → `assets/glass/liquid-glass.css` →
`assets/glass/glass-home.css`. JS: `liquid-glass.js` (defer) →
importmap (`three` → `./vendor/three/three.module.min.js`) →
`scrub-engine.js` → `config-desktop.js` → `vendor/gsap.min.js` →
`vendor/ScrollTrigger.min.js` → `vendor/lenis.min.js` → `fx.js` →
`app.js` → `assets/analytics.js` (defer) → `js/worlds.js`
(`type="module"`) → `assets/cms/config.js` →
`assets/cms/content.js` (defer).

`edit.css` loads last and wins: it re-skins the whole page to
Bricolage Grotesque (display) + Fraunces Italic (accent words) +
Manrope (body), `--ease: cubic-bezier(.19,1,.22,1)`, ivory `#F3EDE1`,
pine `#17423C`, ochre `#B5832F`. `site.css` underneath still declares
Fraunces/Inter Tight tokens — the cascade, not one file, is the design
system. Any V5 refactor that reorders these files changes the design.

---

## 2. Worlds system A — the intro flight (`scrub-engine.js`)

File: `site/scrub-engine.js` (42 KB, 650 lines). Header: "Based on
scroll-world's scrub-engine.js, Copyright (c) 2026 cyw,
https://github.com/oso95/scroll-world, MIT License. Modifications
(byte-split clip parts, load queue, idle rAF, Auto play / Skip tour,
first-ready event, QA hook) Copyright (c) 2026 Sujon Hoque / Zyqor
Studio, MIT."

### Config (desktop `config-desktop.js`, phone `m/config-mobile.js`)

`mountScrollWorld(#world, { hint:"scroll to fly through",
diveScroll:1.3 (phone 1.2), connScroll:0.9, crossfade:0.1,
nav:false, atmosphere:true, tourSeconds:20 (phone 18),
skipTo:"#worlds", skipLabel:"Skip the intro and go to the worlds",
playLabel:"Auto play the intro", sections:[3], connectors:[] })`.

| # | id / label | accent | eyebrow | title | body (exact) | media |
|---|---|---|---|---|---|---|
| 1 | `studio` / Studio | `#17423C` | `Sujon Hoque · Zyqor Studio · West Bengal` | `Websites that feel like a brand.` | `I'm Sujon. I design and build every site on this page: scroll stories, 3D product pages and fast sites for small shops.` | still `d-studio.webp` (118 KB) + clip `d-studio.mp4` (628 KB); `scroll:1.6, linger:0.35`; CTAs: See the work → `#work`, WhatsApp me → wa.me |
| 2 | `concepts` / Concepts | `#8F6420` | `The work` | `Real websites. Real craft.` | `Five live sites with five 3D worlds, plus fourteen Lab concept pages: colour, type and motion ideas you can open and try. All live.` | still only `d-concepts.webp` (168 KB), **no clip** (still scales 1.03→1.17 instead) |
| 3 | `mainstreet` / Main Street | `#17423C` | `Who I build for` | `Websites for small businesses.` | `Barbers, bakeries, florists, garages and cafes in the US. Websites from $300, up to $10k for a full custom build.` | still `d-mainstreet.webp` (185 KB) + clip `d-mainstreet.mp4` (1.4 MB) |

Phone uses `m-studio` (44 KB still / 273 KB clip), `m-concepts`
(43 KB), `m-mainstreet` (30 KB / 312 KB), `scroll:1.4` on scene 1.
Tags: scene 1 `Design / Development / Scroll animation`; scene 2
`5 live sites / 5 worlds / 14 Lab concepts`; scene 3 `From $300`.
Note the copy says "fourteen Lab concept pages" / "14 Lab concepts"
while the Lab section shows 13 brands — a real inconsistency in his
copy (14th = the Lab index itself? **not verified**; flagged in SPEC).

### Mechanics (read in full)

- **Segments:** dives + optional connectors interleaved; here
  `connectors:[]` so 3 dive segments crossfade directly.
  Segment height = `w × vh` (`layout()`); total ≈ (1.6+1.3+1.3)=4.2 vh
  desktop. Stage/copy/sky are `position:fixed`; a `.sw-track` spacer
  creates the scroll length. Last scene never fades to bare
  background — it stays up while `.page` slides over it.
- **Scrub:** scroll → `read()` computes per-segment `local` 0–1,
  `lingerEase(x,L) = (1−L)·x + L·(4(x−.5)³+.5)` remaps time so the
  camera settles mid-scene. Copy opacity: scene 1 greets
  (`smooth(1−pr/0.62)`), last holds CTA (`smooth(pr/0.4)`), middle
  peaks at centre; copy drifts `translateY((0.5−pr)·4vh)`.
  `smooth(x)=x²(3−2x)`.
- **Video:** clips fetched as Blob (`fetch → blob → objectURL`, so no
  HTTP range dependency), `currentTime` scrubbed with lerp
  `cur += (target−cur)·0.18` per rAF, seek epsilon 0.008 s desktop /
  0.02 s phone, never seeks while `video.seeking` (phone flick
  protection). Still is live poster until first frame paints;
  un-clipped stills get Ken Burns `scale(1.03+local·0.14)`.
- **Load queue:** scene 0 preloaded in `<head>` (`window.__swPre`,
  fetch priority high, skipped under reduced-motion/Save-Data);
  others load near-viewport in order `[ci, ci+1, ci+2, ci−1]`,
  max 2 failures then poster-only. `sw:firstready` event releases
  the loader (`app.js`).
- **Tour:** Auto play glides scroll through the journey in
  `tourSeconds` (20 s), slowing to 12% speed while the next clip
  loads (max 4 s wait/segment); any wheel/touch/key takes over.
  Reduced-motion: steps scene-to-scene every 3.2 s. Skip → `#worlds`
  + focus. Route dots + scrollbar + hint (`scroll to fly through`,
  fades by 0.5 vh) built by the engine. `window.__swInfo()` QA hook.
- **Atmosphere:** gradient sky + glow + 20 drifting particles
  (dots/rings, 14–36 s CSS drift, parallax `−y·0.05`); particles
  dropped on coarse pointers / reduced motion.
- **Phone:** `isMobile()` = coarse pointer OR ≤860 px (live);
  `clipMobile`/`stillMobile` supported (his config uses separate
  phone files via the `m/` build instead); iOS priming
  (muted play→pause on first gesture); URL-bar-only resizes ignored.
- **Reduced motion:** `cur` snaps (`·1`), stills at scale 1, no
  particles, tour steps instead of gliding, first-ready from still.

**Triggers:** scroll (scrub), click (route dots, Auto play, Skip),
load (first-ready → loader out). No hover/drag in the intro.

---

## 3. Worlds system B — the five Worlds (`js/worlds.js`)

File: `site/js/worlds.js` (20 KB, 312 lines), ESM:
`import * as THREE from 'three'` + `GLTFLoader` + `MeshoptDecoder` +
`RoomEnvironment`, resolved by the importmap to
`vendor/three/three.module.min.js` (three r170, 676 KB) +
`vendor/three/addons/`. Shared by both builds;
`window.__WORLDS_M` switches the phone profile.

**Stage:** one three.js canvas (`.wd-gl`, z2) between back layer
(`.wd-back`: colour floods, giant words, browser card, ring SVG) and
front layer (`.wd-front`: copy, callouts, rail, HUD). Pin is CSS
sticky inside a 760 vh section. Scroll progress `p` 0–1 is
exponentially smoothed: `pS += (pT−pS)·(1−exp(−8·dt))` (snap under
reduced motion). Chapters are fifths of `p`; chapter copy crossfades
with `sm()` smoothsteps; HUD shows `01 / 05` + name + progress bar;
rail buttons jump via Lenis (`duration:1.4`) or smooth scroll.

**Renderer:** `WebGLRenderer({antialias:!M, alpha:true,
powerPreference:'high-performance'})`, DPR ≤2 desktop / ≤1.5 phone,
ACES tone mapping (exposure 0.95), RoomEnvironment instantly, then
real HDRI (`assets/hdri/hdri.js`, Poly Haven "Studio Small 09" CC0:
512 desktop 413 KB / 256 phone 105 KB) swapped in idle time.
Key + rim directionals + hemisphere. Canvas-texture contact shadows
(256 px, two radial layers). Models meshopt-compressed, textures
anisotropy ≤16, envMapIntensity tuned per material.

**Models (Khronos glTF Sample Assets, recompressed):** desktop loads
`-hd.glb`, phone `-ph.glb` (`SUF`). Shoe loads first (World 01 live
fast), rest stream behind (parallel desktop; sequential with yields
on phone). Lazy: fetch starts at `rootMargin:120%`, rAF only while
intersecting.

| Model | Role | -hd (desktop) | -ph (phone) | Licence (CREDITS.md) |
|---|---|---|---|---|
| MaterialsVariantsShoe | W01 hero + ring | 2.7 MB | 483 KB | © 2021 Shopify, **CC BY 4.0** |
| AntiqueCamera | W02 hero + ring | 3.2 MB (joined, present) | 590 KB | Maximillan Kamps/UX3D, CC0 |
| BoomBox | W03 hero + ring | 959 KB | 172 KB | Microsoft, CC0 |
| WaterBottle | ring only | (see models dir) | — | Microsoft, CC0 |
| GlassVaseFlowers | ring only | 315 KB | 169 KB | Eric Chadwick / Rico Cilliers, CC0 |
| Lantern | ring only | 1.5 MB | 269 KB | sbtron / Frank Galligan, CC0 |

Desktop Worlds payload ≈ 9 MB of GLBs before HDRI; phone ≈ 1.7 MB.
(`-d`/`-m` mid variants also exist in `assets/models/` — 29 MB total
for the folder — but Worlds only uses `-hd`/`-ph`.)

### The five chapters (exact copy from `index.html` Worlds markup)

**W01 · Colourway morph** (`p` 0–0.2). A browser card
(`stride-aero`, word `AERO` behind) holds the shoe. Three colourways
(`CW` in worlds.js): Cobalt (page `#E1EAEF`, acc `#1E7FB8`), Blush
(`#F2E8E3`, `#D9645A`), Night run (`#D8DBDC`, card `#25313A`, acc
`#F0645A`). Scroll auto-cycles colourways (`seg(p,0,0.17)·3`) until
the visitor picks (swatches `.wd-sw` + dots `.wd-dots`, `aria-pressed`
/ `aria-current`); on change the shoe does a 0.9 s 360° spin
(`ease = 1−(1−t)³`) and the material variant
(`KHR_materials_variants`) swaps at 45% of the spin; page/card/ink/
accent/word flood together via `--cw-*` tokens (0.9 s
`cubic-bezier(.6,0,.2,1)` in CSS). Copy: kicker `Sneaker · Cobalt`
(name swaps), headline `Run lighter. Land softer.`, line `The page
takes the shoe's colour. Scroll, or pick a colourway.`, fake shop nav
(`STRIDE`, Run/Trail/Studio pills, search/bag icons), `Shop the drop`
(decorative `aria-hidden`). Idle: shoe bobs `sin(t·1.2)·0.04`, sways
`sin(t·0.6)·0.18`.

**W02 · Giant type behind the product** (0.2–0.4). AntiqueCamera
rises in (`sm(0.17,0.25,p)`), rotates −0.9→0.7 rad across the
chapter, giant word `FRAME` (Archivo 800, `clamp(220px,31vw,560px)`)
behind it. Glass stat chips: `35 mm format`, `f/4.5 brass lens`,
`1 of 1 custom build`. Note (right): `The word sits behind the
object, the object breaks the word. Heavy type, one hero, nothing
else.` Kicker: `World 02 · Giant type behind the product`.

**W03 · Callouts that follow the product** (0.4–0.6). BoomBox slides
in from the right, rotates −0.8→0.8 rad. Four pill callouts —
`Twin bass drivers`, `Glow-dial tuner`, `Tape deck`, `Carry handle`
— anchored to 3D points, projected to screen every frame
(`toScreen()`), dashed SVG leader lines (gold `#B5832F`) drawn to the
pill edge, staggered in (`sm(0.42+k·0.03, …)`). Giant outline word
`LOUD` behind. Kicker: `World 03 · Callouts that follow the product`.

**W04 · Orbit carousel** (0.6–0.8, dark band `is-dark` 0.6–0.9).
Six products on a ring (shoe, camera, boombox, bottle, vase,
lantern — clones), ring rotates `seg(p,0.6,0.82)·2π·0.84` + slow
idle `t·0.04`, depth-scaled (`0.5+fr²·0.45`), front item named:
`01 / 06`, `Stride Aero, sneaker` (labels: Frame No. 4 camera,
Loudbox speaker, Field Flask bottle, Bloom glass vase, Old Town
lamp), sub `Six objects on one ring. Scroll turns it.` Dashed
ellipse SVG behind. Kicker: `World 04 · Orbit carousel`.

**W05 · Organic mask reveal** (0.8–1.0). Blob mask
(`assets/img/blob.svg` + `--ms` size `m5²·330vmax`) opens onto the
Lab teaser: kicker `World 05 · Organic mask reveal`, headline
`One scroll, five worlds. Thirteen more in the Lab.`, pill
`Open the Lab` → `#lab`. Teaser de-zooms 1.12→1.0 as the mask opens.

Background per chapter (`BG`): `#E4E2DD, #EFE8D8, #DCE5DF, #17423C,
#17423C`, lerped near chapter ends. Chapter copy visibility is
opacity+visibility driven; **no-JS / no-WebGL fallback:** renderer
failure adds `.wd-nogl` and returns (copy still in DOM; CSS fallback
behaviour **not fully verified** — V5 QA must check what a no-WebGL
visitor actually sees, since `.wd-ch` starts `opacity:0`).

**Triggers:** scroll (all chapters), click/tap (colourway swatches,
dots, rail jumps), load/idle (model streaming, HDRI swap). No drag
on the 3D stage (`pointer-events:none` on canvas).

---

## 4. `fx.js` effects inventory (desktop premium layer)

File: `site/fx.js` (29 KB, 337 lines). Requires GSAP 3.15.0 +
ScrollTrigger + Lenis 1.3.27 (all local `vendor/`; GSAP standard
licence — see §10). Bails entirely if `!window.gsap`. Phone twin is
`m/fx-m.js` (126 lines, no libraries — see §6). `app.js` (4.6 KB)
is the library-free base layer (loader timing, header solid,
lazy clips, reveals) shared by both builds.

| # | Effect | How (params from code) | Trigger |
|---|---|---|---|
| F1 | Lenis smooth scroll synced to ScrollTrigger | `duration:1.15`, ease `1.001−2^(−10t)`, anchors offset −70/1.4 s, `lagSmoothing(0)` | load (off under reduced motion) |
| F2 | Film grain overlay | `.grain` div (tile `assets/color/grain.webp`) | load |
| F3 | Loader counter + curtain | 0→100% bumped by real milestones (DOM 30, fonts 48, hero still 72, clip blob 92, firstready 100), lerp 0.09/frame, curtain out 260 ms after 100 | load |
| F4 | Split-text headings | word spans `--i` stagger, `aria-label` preserved, IO threshold 0.15 | scroll into view |
| F5 | Kicker scramble | charset `ABC…/+-`, 22 frames, left-to-right resolve | scroll into view (0.6) |
| F6 | Nav roll links | text duplicated `data-t`, CSS roll on hover | hover |
| F7 | Magnetic elements | `quickTo` 0.6 s `power3`, strength 0.3 (icons 0.5, back-to-top 0.4) | pointer move (fine pointers) |
| F8 | Custom cursor | dot instant + ring `quickTo` 0.45 s `power3`; labels via `data-cursor="Label\|icon\|gold"` (e.g. `Drag\|drag\|ivory`, `View site\|ext`, `Top\|up`); dark-section aware | pointer move/over/down |
| F9 | Click particles + ring | canvas burst 18 (interactive) / 10 particles, gold palette, gravity 0.12, drag 0.97; ring expands to 60 px | pointer down |
| F10 | In-button ripple | span 2.2× button size, 800 ms | pointer down |
| F11 | Velocity marquee | base 0.6 px/frame + `min(8, |vel|·0.25)`, direction flips with scroll, skew `−vel·0.35` clamp ±10°; two rows opposite | scroll (while visible) |
| F12 | Horizontal project gallery `#work` | CSS sticky pin (not ST pin — CLS fix noted in code), `x:−dist`, scrub 0.8, progress bar + `01 / 04` counter, per-card media parallax `xPercent 6→−4` (containerAnimation), drag-to-scroll (×1.4), prev/next buttons | scroll / drag / click (>1000 px only) |
| F13 | Tilt + glare on project screens | `rotationX/Y` ±7°/9°, perspective 1100, 0.8 s `power3`; hover forces clip play | hover (fine, motion-ok) |
| F14 | Parallax: case images, portrait | `yPercent −7→7` scale 1.16 / `−6→6` scale 1.12, scrub | scroll |
| F15 | Section expand `.xpand` | `clipPath inset(0 4% … round 56px) → inset(0)` scrub top 95%→25% | scroll |
| F16 | Case/step rise | `y:80+i·40 → 0` / `y:60 → 0` scrub | scroll |
| F17 | Giant footer wordmark `.bigmark` | letters `yPercent 100→0`, stagger 0.06, `power2.out` scrub | scroll |
| F18 | Curtain reveals (case img, portrait) | clip reveal, parent observed (clip hides box from IO) | scroll into view |
| F19 | Pricing spotlight | `--mx/--my` radial follow, `--so` 1/0.6 | hover |
| F20 | Copy-email + toast | clipboard (execCommand fallback → mailto), toast 3.4 s with Gmail link | click / Enter / Space |
| F21 | WebGL aurora (contact finale) | fragment-shader fbm (4 octaves), ink/teal/aqua/gold, mouse-lerped 0.04, half-res, IO-gated; CSS fallback if no WebGL; static frame under reduced motion | scroll into view + pointer move |
| F22 | Back-to-top ring | progress ring `stroke-dashoffset`, shows after 2.2 vh, fly-out 1.5 s, scroll 2.2 s | scroll / click |
| F23 | Audit pass: progress bar, header-over-dark, active nav, external→new-tab | rAF-throttled scroll handler | scroll |
| F24 | Lazy project clips (`app.js`) | `data-src` videos load at 120 px margin, play ≥25% visible, per-card Auto play/Pause pill (`aria-pressed`), off under Save-Data/reduced motion | scroll / click |
| F25 | Reveals (`app.js`) | `[data-reveal]` IO, `rootMargin 0 0 −6%`, threshold 0.06 | scroll |
| F26 | Liquid glass (`assets/glass/liquid-glass.js` + CSS) | `lg-on` always; `lg-lite` phones (no refraction); `lg-hi` desktop: pointer specular + scroll rim; Chromium edge refraction via per-size SVG displacement (signed-distance rounded-box map); off for reduced motion/transparency/Save-Data. Applied via `#lg-map` JSON (22 selectors: header pills, tour buttons, worlds swatches/dots/rail, lab shots, price buttons, footer cards…) | load / pointer / scroll |

Reduced-motion handling is per-effect (Lenis off, scramble off,
marquee static, aurora static frame, clips manual) — thorough, but
scattered; V5 must re-verify each (SPEC §7).

---

## 5. The Lab — 13 concepts

Index: `site/lab/index.html` ("The Lab · 13 brand projects"). Intro
copy (exact): `13 brands that do not exist, built to answer one
question each.` + `Can a colourway repaint the whole room? Can a
watch sit behind its own name? Can you scrub a pour of ink with your
thumb? Every page here is a working answer: built in three.js, GSAP
and plain CSS, with a light build for phones.` Stats (real, from
the index): Brands 13 · 3D/WebGL 11 · Real footage 03 · Clients
shown 00. Homepage Lab intro: `Each is a full mini site built around
one idea, with a mode switch. Try them.` + note `Each one is
designed and built by me.`

Every concept: own folder with `index.html` (desktop) + `m.html`
(phone) + `app.js` (+ concept JS) + `style.css`/`m.css` +
`poster.webp`/`poster-m.webp`, shared kit in `lab/_kit/`
(`kit.js`, `gl.js`, `chrome.js`, `registry.js`, `nogl.js`,
`nogl-map.js`, `videoflow.js`, `lab.css`, `lab-ui.css`) and
`lab/_template/`. Per `docs/DESIGN_NOTES.md`, each concept also has
one visitor-controlled MODE that transforms the whole page, and
studies one pattern family (A–K, see SPEC §9).

| Brand № (homepage) | Concept | Path / live URL | One line (homepage, exact) | Demonstrates (meta description + DESIGN_NOTES) |
|---|---|---|---|---|
| 01 | Stride Aero | `lab/stride/` · https://zyqor-portfolio.vercel.app/lab/stride/ | `Sneaker. Colourway morph in a browser card.` | Colourway morph in browser card, feature callouts, giant type (A/F/J). Mode: colourway |
| 02 | Meridian | `lab/meridian/` | `Watch. Giant type behind the product.` | Giant type, travelling object, image-in-text headline (B/C) |
| 03 | Hush One | `lab/hush/` | `Headphones. 3D scroll spin, exploded view, callouts.` | 3D scroll spin, exploded view, callouts (F/K). Mode: ANC quiet |
| 04 | Ember & Oak | `lab/ember/` | `Coffee roasters. Paper-tear reveal, travelling cup.` | Paper-tear reveal, travelling cup, outline giant type (C/D). Mode: roast level |
| 06 | Dew Theory | `lab/dew/` | `Skincare. Cloud world, podium, ingredient orbit.` | Cloud world, podium, ingredient orbit (E/H). Mode: AM/PM |
| 07 | VOLT | `lab/volt/` | `Sparkling energy. Can into wordmark, flavour flood.` | Can into wordmark, flavour flood, kinetic type (A/B/G). Mode: Charged |
| 08 | Umami Ring | `lab/umami/` | `Ramen bar. Orbit carousel menu.` | Orbit carousel menu, colour per dish (E). Mode: spice level |
| 09 | Signal Studio | `lab/signal/` | `Creative agency. Radial card fan, bento, physics.` | Radial card fan, bento, physics playground — `vendor/matter.min.js` (E/G/K). Mode: Calm/Loud |
| 10 | Volta One | `lab/volta/` | `Electric car. Giant name swap, night mode, spec track.` | Giant name swap, night mode, spec track (B/H/K). Mode: Day/Night |
| 11 | Nook | `lab/nook/` | `Furniture. Accordion colour bars, odometer counter.` | Accordion colour bars, odometer counter, room world (H/I). Mode: collection colour |
| 14 | Rise No.3 | `lab/rise/` | `Sparkling strawberry water. A slow-motion splash, frame by frame.` | Real-time 3D can, orbiting strawberries, bubbles (index says "Scroll-scrubbed real footage" — homepage line is newer; **discrepancy flagged**) |
| 15 | Fumée | `lab/fumee/` | `Perfume house. A live smoke field and a liquid swap between three scents.` | WebGL smoke field, pinned liquid scent swap, kinetic type (D/G) |
| 18 | TALUS Ridge C1 | `lab/cadence/` | `Carbon trail bike. A real scanned bike that explodes on scroll, plus dusk mode.` | Scroll-driven exploded view, colourways, dusk mode (F/K) |

Brand numbers skip 05, 12, 13, 16, 17 (retired concepts; numbers
kept stable). All 13 are in `sitemap.xml`. Lab assets live in
`assets/lab/<name>/` (41 MB total — GLBs, PBR textures, stills);
each concept page also carries `poster.webp` used by the homepage
Lab cards (`lab/<name>/poster.webp`, verified in `index.html` img
list). **Four desktop GLBs are still split in `.part1/.part2`**
(stride-d, volta, chair-d, talus-d — see §9); their concept pages
cannot load those models until `join-parts` runs. Phone `-m.glb`
variants are present and whole.

Other site areas (in sitemap, linked from (07) studio index):
`color/` (colour theory page), `process/`, `services/`,
`studio/type/` (type studies), `studio/case/` (case study with
`vessel3d.js`), `privacy.html`, `404.html`. `media/concepts/` holds
two phone clips (n020, p017) for the library/components sections
(`sections.css` `.cv-row` 9:16 frames).

---

## 6. Phone build (`m/`) approach

**Separate build, not responsive-only.** Root `index.html:7` redirects
`≤860px` or coarse-portrait to `m/` (preserving search+hash);
`m/index.html:6` redirects back on wide screens unless `?desktop=1`.
Canonical stays the desktop URL; `rel=alternate` points to `/m/`.

- `m/index.html` (211 lines vs 225): same sections/copy, recomposed
  markup (`.mproj` cards, swipe gallery `.sw-gal` for projects,
  `<details class="m-menu">` section menu, body `is-mobile`).
- `m/config-mobile.js`: same 3 intro scenes, phone stills/clips,
  `diveScroll:1.2`, `tourSeconds:18`.
- `m/fx-m.js`: library-free twin of `fx.js` — loader counter,
  split-text, scramble (18 frames), tap burst+ripple (10 particles),
  swipe gallery dots/counter, marquee IO-gated CSS animation,
  curtain reveals, copy-email with `navigator.vibrate(12)`, CSS
  aurora (no WebGL), back-to-top. No cursor, no magnetic, no tilt,
  no Lenis (native scroll), no horizontal gallery (swipe instead).
- `m/m.css` + `m/worlds-m.css`: phone layout; Worlds phone defaults
  differ (initial `--cw-*` is a dark card `#1E2F3E` vs desktop light
  — first-paint colour differs between builds; flagged).
- `js/worlds.js` with `__WORLDS_M=1`: DPR 1.5, AA off, `-ph.glb`
  models, sequential decode, HDRI 256, tighter ring (`VW·0.4`),
  no idle particles in intro (coarse check in engine).
- `app.js` shared. Liquid glass `lg-lite` (no refraction/pointer).

Lab concepts mirror this: `m.html` + `m.css` per concept.

---

## 7. Copy inventory (exact lines, homepage)

Counting note: V4's rule (body words only; labels/tags/buttons/
numbers/URLs excluded) is applied in SPEC §3. Raw visible text on
the homepage is ~1,098 words including nav/labels/buttons (measured
by tag-strip 2026-12-05) — the budget question is body copy, counted
properly in SPEC.

**Intro (config):** see §2 table (titles + bodies exact).

**Worlds:** see §3 (W01–W05 exact).

**Marquee:** `Custom-built · HTML5 & JavaScript · Fast on phones ·
Design to launch · Motion that helps` (aria-label: "Custom-built.
HTML5 and JavaScript, fast on phones, from design to launch. Motion
that helps.").

**(01) Selected work.** Kicker `(01) Selected work`. H2 `Four live
sites. Go on, open one.` Lead `Real captures from the live sites, on
desktop and phone. Each card opens the live site.` Note `Every
project here is designed and built by me, end to end.`

| Card | Tag | Line (exact) | Chips | Link(s) |
|---|---|---|---|---|
| Ferneau `01 / 04` | Concept · Shop + app | `My own concept hair-care store: a 3D store site, a React Native app and a demo admin. Test payments only; nothing can be purchased.` | React Native + Expo · TypeScript · three.js · Node API | https://ferneau-concept.vercel.app/ + `/app/` (Open the app (phone view)) + `/admin/` (Admin dashboard); CTA `Open the store` |
| Fizzly `02 / 04` | (Brand site) | `My own concept soda brand site: bold colour, big type and a hero can you can grab and throw. Nothing can be purchased.` | Scroll story · Brand site | https://fizzly-soda.vercel.app/ |
| Stillroom `03 / 04` | Concept · Coffee menu | `My own concept coffee menu with category filters and a working sample order. Nothing can be purchased.` | Menu · Filters · Sample order | https://zyqor-stillroom.vercel.app/ |
| Hotcoal Kitchen `04 / 04` | Concept · Pizza | `My own concept wood-fired pizzeria: build your pizza in 3D, watch it bake in the brick oven, then send a sample pickup order. Nothing can be purchased.` | 3D pizza builder · Bake animation · Sample order | https://hotcoal-kitchen.vercel.app/ |

Browser-bar labels show the bare domains. Each card: desktop capture
+ phone capture + looping clip (see §8).

**(02) Real projects.** Kicker `(02) Real projects`. H2 `Working
apps and a game. Open one.` Lead `Real projects, working today.
Each card opens the app or game.`

| Card | Tag | Line (exact) | Chips | Link |
|---|---|---|---|---|
| BoloFlow `01 / 03` | Original app · Android | `A voice translator for Android. Speak in Hindi, Hinglish or another language; copy the translation into any app, or listen and share.` | Android · Floating button | `Download APK · v1.13.53 · 21 MB` → `/downloads/1-BoloFlow.apk?v=1.13.53` (**file not in source zip** — hosted on live site; PROJECTS.md absolute: https://zyqor-studio-portfolio.vercel.app/downloads/1-BoloFlow.apk?v=1.13.53) |
| Driftwing `02 / 03` | Original game · Web + Android | `A one-touch arcade game with golden-fantasy art. Built in HTML5 and JavaScript, with an Android build. The clip here is real gameplay.` | HTML5 game · One touch | https://driftwing-game.vercel.app/ (`Play the game`) + `Download APK (v2 beta, 4 MB)` → `/downloads/2-Driftwing-v2-beta.apk?v=2.0.0-beta` (also not in zip) |
| Daymark `03 / 03` | Web app · Planner | `My own weekly planner. Add, finish and remove tasks; they stay in your own browser.` | Web app · Saved in browser | https://zyqor-daymark.vercel.app/ (`Open the planner`) |

**(03) The Lab.** Kicker `(03) The Lab`. H2 `Thirteen brands, built
and live.` Lead + note + 13 one-liners: see §5 table (exact).

**(04) About.** Kicker `(04) About`. H2 `One person. Start to
finish.` Body: `I'm Sujon Hoque. Zyqor Studio is me: a self-taught
web designer and developer in West Bengal, India.` + `Every project
here is designed and built by me, from first layout to live link.`
Quote: `"A good website doesn't ask people to work hard to
understand it."` — `Sujon, on how he works`. Rows: Design `A layout
and type built for your business and the people who buy from it.` ·
Build `Custom-built and light on phones. Motion only where it earns
its place.` · Launch `A live link you can open, share and put on
your Google listing.` Portrait `assets/img/sujon.webp` (68 KB) +
`sujon-sm.webp` (32 KB), alt `Zyqor Studio character`.

**(05) Pricing.** Kicker `(05) Pricing`. H2 `Websites from $300, up
to $10k.` Rows: `$300 / Starting point / A clean, fast site for a
local shop: who you are, what you sell, how to reach you.` ·
`Quoted / Custom build / More pages and a custom design made around
your brand.` · `Up to $10k / Full scroll story / Custom design with
scroll animation and 3D, like the Lab.` Closing: `Scope, timing
and price are agreed in writing before any work begins.` CTAs:
`WhatsApp me for a quote`, `Email me instead`.

**(06) Contact.** Kicker `(06) Contact`. H2 `Have something to
make?` Line: `Send your business name and what you want people to
do on the site. I'll reply with an idea and a price.` Ways:
WhatsApp `+91 95479 08593` (https://wa.me/919547908593?text=Hi%20Sujon%2C%20I%20saw%20your%20portfolio%20and%20I%20want%20a%20website.),
Email `zyqorbusiness@gmail.com` (mailto:?subject=Website%20project
+ Copy button), Instagram `@yoo_zyqor`
(https://www.instagram.com/yoo_zyqor?xtok=MXZram9rMWVmc2dtag==).
**Discrepancy:** `docs/PROJECTS.md` lists Instagram `@zyqor_og`;
homepage + JSON-LD say `@yoo_zyqor`. Owner to confirm (SPEC open
question). Also PROJECTS.md lists two live sites not on the
homepage: Anvaya (https://anvaya-saree-concept.vercel.app/) and
Interior Concept Gallery
(https://interior-concepts-gallery.vercel.app/) + Shadow of the
Pass (playtest, not public; `assets/img/shadow.webp` exists).

**(07) Studio index + footer.** Giant `Zyqor` wordmark. Links:
How I work → `process/`, Services → `services/`, Colour theory →
`color/`, Studies/Type → `studio/type/`, Case study →
`studio/case/`, Lab/All brands → `lab/`. Footer line: `© 2026
Zyqor Studio · Design and development, West Bengal, India. Every
brand shown is designed and built by me.` + model credits paragraph
(Materials Variants Shoe © 2021 Shopify CC BY 4.0 via Khronos;
Antique Camera, BoomBox, Water Bottle, Glass Vase Flowers, Lantern
CC0; Studio Small 09 HDRI CC0) + `Privacy and terms` →
`privacy.html` + `Back to top`.

**Real links summary (homepage):** 4 concept sites (+2 Ferneau
sub-links), Driftwing web + 2 APKs, Daymark, 13 Lab relative links
(+ `lab/` index), `services/`, `process/`, `color/`, `studio/case/`,
`studio/type/`, `privacy.html`, WhatsApp, mailto
`zyqorbusiness@gmail.com`, Instagram. Liveness **not re-fetched** in
this study (sandbox); `docs/PROJECTS.md` (checked 27 Oct 2026) +
`tools/check-links.mjs` are the owner's own gate — re-run at build.

---

## 8. Assets inventory

### Real captures per project (`assets/p/`, 8.6 MB)

Pattern per project: `<name>-v.webp` (desktop capture, lazy via
`data-lsrc`), `<name>-phone.webp`, `<name>-sm.webp`, `<name>.webp`,
`<name>.mp4` (desktop clip), `<name>-phone.mp4`. Verified on disk:

| Project | Desktop still | Phone still | Desktop clip | Phone clip |
|---|---|---|---|---|
| ferneau | 36 KB | 28 KB | 694 KB | 226 KB |
| fizzly | 94 KB | 52 KB | 1.6 MB | 1.1 MB |
| stillroom | 29 KB | 26 KB | 535 KB | 549 KB |
| hotcoal | 86 KB | 43 KB | 142 KB | 118 KB |
| driftwing | 63 KB | 38 KB | 1004 KB | 428 KB |
| daymark | 55 KB | 39 KB | 702 KB | 586 KB |
| boloflow (`assets/img/`) | 35 KB | 14 KB (sm) | — (app; stills only) | — |
| shadow (`assets/img/`) | 50 KB | 17 KB (sm) | — | — |

Plus `assets/p/anvaya-*` and `interior-*` sets (per CREDITS.md;
not on homepage). These are the real captures V4 lacked — V5 uses
them, so V4's "typographic cards" shortfall closes.

### Hero / intro media (`assets/hero/`, 3.2 MB)

`d-studio` 118 KB + 628 KB, `d-concepts` 168 KB (still only),
`d-mainstreet` 185 KB + 1.4 MB; `m-*` equivalents (44/273 KB,
43 KB, 30/312 KB). Personal content, all rights reserved (§10).

### Fonts (`assets/font/`, 992 KB, 21 woff2 — all SIL OFL 1.1)

Homepage actually loads: Bricolage Grotesque axes (125 KB,
preloaded), Manrope var (25 KB, preloaded), Fraunces normal+italic
(33+40 KB), Inter Tight (31 KB), Archivo 800 (22 KB, Worlds).
The rest serve Lab concepts/pages: Anton, Archivo var, DM Sans,
Fraunces axes, Instrument Serif ×3, Inter var, JetBrains Mono
400/500, Playfair var, Space Grotesk, Unbounded ×2, Cormorant
Garamond ×6 (in `assets/lab/fumee/`). `OFL-JetBrainsMono.txt`
included. Fontshare fonts were removed 2026-10-31 (CREDITS.md).

### HDRI (`assets/hdri/`, 2.1 MB)

`studio_1k.hdr` 1.6 MB / `studio_512.hdr` 413 KB / `studio_256.hdr`
105 KB + `hdri.js` loader (ESM, RGBELoader, PMREM, idle swap,
never throws). CC0.

### Glass (`assets/glass/`, 40 KB)

`liquid-glass.css` (139 lines) + `liquid-glass.js` (enhancer, §4
F26) + `glass-home.css` / `glass-lab.css` / `glass-pages.css` +
README. His own system (Oct 27 2026).

### Models

- `assets/models/` 29 MB: 12 Khronos models × `-d/-m` (+ `-hd/-ph`
  for the 6 Worlds ones). Worlds uses 6 (table §3). Others
  (Avocado, CarConcept, DiffuseTransmissionPlant,
  IridescentDishWithOlives, SheenChair, ToyCar) are lab/_test only
  per CREDITS.md — **do not ship on homepage**.
- `assets/lab/` 41 MB: per-concept GLBs + PBR textures (hush knit/
  leather/shell maps, nook room set, umami 5 bowls, meridian watch
  1.9 MB, ember 1.7 MB, cadence talus-m 2.0 MB, dew bottle 519 KB,
  volt can 327 KB, stride-m 309 KB…). Lab pages only.
- `assets/studio/` 2.1 MB, `assets/pm/` 2.2 MB, `assets/pages/`
  456 KB, `assets/color/` 152 KB (grain + OG), `assets/cms/` 8 KB,
  `media/` 5.3 MB (concepts clips), `lab/` pages 3.4 MB,
  `vendor/` 2.5 MB (three 676 KB + addons incl. basis/draco
  transcoders ~1.3 MB — only GLTF+Meshopt+RoomEnv+RGBE are used by
  Worlds; draco/basis/KTX2 ship unused on homepage).

### V4 assets (for the merge decision)

`assets/3d/` 2.7 MB: Blender speaker turntable, 48 frames × 3
colourways (lagoon/ember/ink, 600×750 WebP + poster, MIT). Fonts
260 KB (Bricolage/Archivo/JetBrains Mono, OFL). Grain PNG 7.4 KB,
OG PNG 124 KB, favicon set. V4's speaker is **not** in his source;
his Worlds shoe/camera/boombox replace it in V5 (SPEC §6) — the
turntable stays as fallback/poster option only if owner wants it.

---

## 9. Perf weight breakdown + build gotchas

| Area | Size (measured) | Notes |
|---|---|---|
| `site/` total | 102 MB, 880 files | Whole deploy incl. Lab |
| `assets/` | 89 MB | lab 41 + models 29 + p 8.6 + hero 3.2 + pm 2.2 + hdri 2.1 + studio 2.1 + font 0.99 + rest |
| Homepage code (HTML+CSS+JS, uncompressed) | HTML 51 KB; CSS ~92 KB (site 17 + fx 20 + worlds 11 + edit 21 + sections 1.5 + glass ~20); JS ~1.0 MB (three 676 + gsap 72 + ST 44 + scrub 42 + fx 29 + worlds 20 + lenis 19 + app 4.6 + addons ~140) | three.js dominates; all local, no CDN |
| Homepage first paint (approx.) | HTML+CSS+fonts(150 KB preloaded)+hero still 118 KB ≈ 0.5 MB before JS executes; hero clip 628 KB streams behind | LCP = hero still (preloaded) |
| Worlds lazy payload | desktop GLBs ≈ 9 MB + HDRI 413 KB; phone ≈ 1.7 MB + 105 KB | Starts at 120% rootMargin; shoe first |
| Project clips (lazy, per card) | 118 KB–1.6 MB each | Only near-viewport; paused off-screen |

**Gotchas found on disk:**

1. **Four GLBs missing (parts only):** `stride-d.glb` (3.7 MB),
   `volta.glb` (3.9 MB), `chair-d.glb` (3.4 MB), `talus-d.glb`
   (3.3 MB) exist only as `.part1/.part2` (+ credit json).
   `AntiqueCamera-hd.glb` (3.2 MB) **is** joined/present.
   `tools/join-parts.mjs` (read, safe: concatenates parts, verifies
   SHA-256 against `tools/parts.json`, writes output; Vercel runs
   it as `buildCommand` per `vercel.json`) must run before those
   four Lab pages (desktop) work. It was **not run** in this study.
2. **ESM + fetch ⇒ http required.** `js/worlds.js` and
   `assets/hdri/hdri.js` are ES modules via importmap;
   `scrub-engine.js` and GLTFLoader `fetch()` clips/models.
   Chromium blocks module scripts and `fetch()` on `file://`
   (CORS/null origin). V4's file:// QA route **cannot** test V5's
   hero. QA must serve over local http (SPEC §8).
3. **APKs not in zip.** `/downloads/*.apk` links resolve on the
   live host only. V5 either links absolute to the live host or
   owner supplies the files.
4. **CMS + analytics phone home.** `assets/cms/content.js` fetches
   a Cloudflare Worker (`ZYQOR_CMS_URL` in `config.js`) and can
   overwrite `[data-cms]` text at runtime; `assets/analytics.js`
   posts opt-in events to `zyqor-portfolio-cms.…workers.dev`.
   Both degrade silently offline, but V5 must decide: keep (needs
   worker alive) or strip for a pure static build. SPEC: strip
   from V5 build, keep copy hardcoded (owner decision flagged).
5. **Copy drift:** "fourteen Lab concept pages" vs 13 brands;
   Rise index line ("real footage") vs homepage line ("splash");
   Instagram handle; Worlds phone initial palette ≠ desktop.
   All flagged for owner, none silently "fixed" in STUDY.
6. **`matter.min.js` (82 KB)** is only needed by Signal Studio;
   homepage doesn't load it (verified: not in index script list).

---

## 10. Licences (CREDITS.md + LICENSE.md)

`CREDITS.md`: 711 lines, generated 2026-10-29 from 519 credit
files; 329 `*.credit.json` files inside `site/` (counted).
`node tools/credits-check.mjs` is the owner's gate (not run here).

- **Code:** MIT (Zyqor Studio). `scrub-engine.js` adapted from
  scroll-world (MIT, cyw) — notice kept in file.
- **Personal content — all rights reserved, NOT MIT:** Zyqor name/
  logo, Sujon's photo, project copy, intro clips, case-study
  videos. Fine for V5 (owner's own portfolio) but must not be
  presented as MIT reusable.
- **Fonts:** SIL OFL 1.1 (all self-hosted woff2). Fontshare (ITF)
  fonts removed 2026-10-31; Mixkit clips removed (Wikimedia CC BY
  replacements; rise now own 3D render).
- **3D models:** Khronos glTF Sample Assets — CC0 (AntiqueCamera,
  BoomBox, WaterBottle, GlassVaseFlowers, Lantern, Avocado,
  SheenChair, ToyCar) and **CC BY 4.0** (MaterialsVariantsShoe ©
  Shopify, CarConcept, DiffuseTransmissionPlant,
  IridescentDishWithOlives) — attribution required; homepage
  footer already credits the shoe. Poly Haven models/textures CC0
  (Nook room, HDRI). Sketchfab CC BY 4.0 items inside Lab concepts
  (e.g. coffee beans) — per-concept credits in CREDITS.md.
- **Photos:** Wikimedia Commons CC BY 2.0/3.0/4.0 (+ CC BY-SA kept
  with attribution, marked in CREDITS.md). One flagged REVIEW item:
  CC BY 3.0 US (ported) — "confirm it counts" (owner's own note).
- **Vendor:** three.js MIT (r170); GSAP 3.15.0 standard licence
  (free tier; **verify** current terms before commercial reuse —
  and `assets/lab/fumee/SplitText.min.js`: confirm its licence
  covers this use; flagged, not asserted); Lenis (MIT per upstream
  — **verify** from vendor file header at build; header read shows
  version 1.3.27 only); Matter.js (MIT upstream — same verify note).
- **Beast/V4 assets:** MIT (Zyqor Studio) + OFL fonts. V4
  `credits.json` is clean (no stock/AI/reference assets).

**Not verified in this study:** live-link liveness, fps/smoothness
on hardware, Safari/iOS behaviour, screen-reader pass, GSAP/
SplitText licence scope, CMS worker liveness, whether `-hd` models
hold up at DPR 2 close-up (rendered, not measured).
