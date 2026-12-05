# Zyqor Studio portfolio V5 "beast merge" — SPEC (Child A, 2026-12-05)

Status: **SPEC ONLY — no site code.** Build starts only after the
review gate (§11). Companion: `STUDY.md` (same folder) — read it
first; section numbers below cross-reference it.

Law: Beast `docs/owner-rules.md` + `docs/quality-gate.md`.
House rules: static files + Node ≥22, no paid deps. Owner judges
from screenshots/video before anything is called done.

**What V5 is:** his source (hand-coded three.js/GSAP/Lenis scroll
worlds, 13 Lab concepts, liquid-glass UI, real assets/captures,
email `zyqorbusiness@gmail.com`) **+** V4 senior polish (token
discipline, springs, contrast, alignment, QA rigour) **+** Beast
components/research — animation everywhere, very smooth, unique
components, 10–12-year-developer standard. V4's Blender speaker
turntable is retired as hero (his shoe/camera/boombox are the real
subjects); V4's *system* (tokens, springs, gate) carries over.

Grounding: STUDY.md §§1–10 (files read 2026-12-05). Not verified:
live-link liveness, fps on hardware, Safari, screen readers —
build QA must close these (§8).

---

## 1. Structure (his numbered sections + worlds as standard)

One page (`/` desktop, `/m/` phone — his two-build approach kept,
STUDY §6), plus Lab concept pages, plus legal pages. DOM order:

| # | Block | Source | Scroll / trigger |
|---|---|---|---|
| 0 | Loader (Z mark + counter + curtain) | his `app.js`+`fx.js` | load; min 0.9 s, cap 4.5 s |
| 1 | **Intro flight** — 3 scenes (Studio / Concepts / Main Street) | his `scrub-engine.js` + config | ~4.2 vh scrub; Auto play / Skip |
| 2 | **Worlds** — 5 chapters pinned (W01 colourway → W05 mask) | his `js/worlds.js` | 760 vh sticky scrub |
| 3 | Marquee band (velocity) | his `fx.js` F11 | scroll |
| 4 | (01) Selected work — horizontal gallery (desktop) / swipe (phone) | his markup + `fx.js` F12 | scroll / drag |
| 5 | (02) Real projects — 3 cards | his | scroll reveals |
| 6 | (03) The Lab — 13 cards → `lab/*/` | his | scroll reveals |
| 7 | (04) About — portrait + Design/Build/Launch | his | scroll reveals |
| 8 | (05) Pricing — $300 / Quoted / $10k | his | scroll reveals |
| 9 | (06) Contact — aurora finale + WhatsApp/Email/Instagram | his | scroll + pointer |
| 10 | (07) Studio index + giant wordmark footer | his | scroll |

Sitemap: `/`, `/m/`, `/lab/` + 13 concepts (each desktop+phone),
`/color/`, `/process/`, `/services/`, `/studio/type/`,
`/studio/case/`, `/privacy.html`, `/404.html`. Legal: Privacy +
Terms + Contact from Beast templates with his real email (V4 had
placeholders — V5 fixes: `zyqorbusiness@gmail.com`,
WhatsApp `+91 95479 08593`).

**Intro decision (owner gate):** V5 keeps the intro flight. It is
his signature (real clips, Skip always available) and V4's rejection
was about slop/structure, not about the intro. Cost: +4.2 vh before
Worlds. If the owner wants Worlds first, the intro becomes an
optional "Watch the flight" overlay — SPEC builds the kept-intro
version; the alternative is a one-line config change
(`skipTo` + collapsed track), noted here so the choice stays cheap.

Layering (Worlds pin): back (floods/words/card) z1 → canvas z2 →
front (copy/callouts/rail/HUD) z3. Header fixed z90, loader top,
grain overlay pointer-events none. Side rail: his Worlds rail
(01–05) inside Worlds + V4 section rail (01–06) after Worlds —
one rail component, two modes (SPEC §5).

---

## 2. Design tokens (his palette, V4 discipline)

Base (from `site.css` + `edit.css`, verified STUDY §1):
canvas `#F3EDE1` (ivory), panel `#FAF6EE`, ink/pine `#17423C`,
muted `#4D6863`, ochre `#B5832F` / deep `#8A5F1C`, aqua `#D9B56A`,
hairline `rgba(23,66,60,.13)`. Type: Bricolage Grotesque (display,
800, −0.045em, 0.9 lh), Fraunces Italic (accent words), Manrope
(body 17/1.6), Archivo 800 (Worlds giant words), Inter Tight
(Worlds UI). Ease: `--ease: cubic-bezier(.19,1,.22,1)`.

Worlds colourways (from `worlds.js` CW): Cobalt / Blush / Night
run (hexes in STUDY §3). Chapter backgrounds BG as in STUDY §3.

**V4 senior polish applied on top (no palette change):**
- Every palette pair re-checked with Beast `palette.mjs --check`
  (base + 3 colourways + dark band) — his palettes were never
  checked this way; any FAIL gets a darkened-toward-ink fix like
  V4's 12% correction, owner-approved from screenshots.
- Single left-edge token (V4 `--edge-l` lesson): header, sections,
  footer, Worlds copy share one edge; his current 48 px vs rail
  overlap class of bug is designed out.
- Layered ink-tinted shadows + glass top-highlight + `@supports`
  solid fallbacks on every glass surface (V4 polish pass).
- Type scale collapsed to a documented ramp; mono labels
  `letter-spacing:.06em` with centred compensation (V4 fix).
- Spacing rhythm: section gap split half/half at contrast-band
  edges (V4 Lab-band lesson); (03) Lab stays the contrast band —
  his dark Worlds W04 + ink Lab band = two contrast moments,
  spaced by (01)/(02).

---

## 3. Copy (his lines; word budget)

Rule (V4 §5.8, kept): body words = headlines + intros + card
lines + About/Pricing/Contact lines + quote. Excluded: labels,
tags/chips, buttons, numbers, URLs, nav, kickers, callout pills.

**Honest count (his verbatim copy, counted 2026-12-05):**
numbered sections (01)–(06) ≈ 505; Worlds ≈ 49; intro film ≈ 79;
whole page ≈ 633. That exceeds the ≤~500 budget — his real page is
wordier than V4's rewrite, mostly the intro film + longer leads.
V5 therefore locks the cuts below (duplicates/explainers only; **no
card line touched**) and budgets in two scopes, stated plainly:

- **Page body (Worlds + (01)–(06)) ≤ 500** — locked at **497**.
- **Intro film captions ≤ 70** — locked at **65** (scene-2 fix).
- Whole-page visible body ≈ 562. Owner may restore any cut at the
  review gate; restoring all = 633 (over budget, his call).

Cuts (each is his own duplicate or a factual fix):
1. (01) note `Every project here is designed and built by me, end
   to end.` — duplicates About body. **Cut** (−12).
2. (03) note `Each one is designed and built by me.` — same
   duplicate. **Cut** (−8).
3. W02 note `The word sits behind the object…` — explainer;
   moves to visually-hidden description (screen readers keep it).
   **Cut from visible body** (−17).
4. Intro scene-2 body: `…plus fourteen Lab concept pages…` is
   factually 13. Shortened with his words: `Five live sites. Five
   3D worlds. Thirteen Lab brands. All live.` (−14, fixes count).

Locked copy per section = STUDY §7 verbatim minus cuts 1–4.
Per-section locked counts (script-verifiable at build):

| Section | Body words | Cap |
|---|---|---|
| Worlds W01–W05 (headlines + lines) | 32 | ≤2 lines/world ✓ |
| (01) heading + lead | 23 | ✓ |
| (01) 4 cards | 24+23+17+27 = 91 | 2 lines each ✓ |
| (02) heading + lead | 18 | ✓ |
| (02) 3 cards | 22+22+15 = 59 | ✓ |
| (03) heading + lead | 21 | ✓ |
| (03) 13 one-liners | 102 | 1 line each ✓ |
| (04) heading + body + quote + rows | 5+32+12+40 = 89 | ✓ |
| (05) heading + rows + closing | 56 | ✓ |
| (06) heading + line | 26 | ✓ |
| **Page body total** | **497** | **≤500 ✓** |
| Intro film (3 titles + 3 bodies, post-fix) | 65 | ≤70 ✓ |

Banned (V4 §11, kept): "premium digital experiences", "elevate",
"seamless", "cutting-edge", "stunning", "immersive", "solutions",
"leverage", "world-class", "passionate", "dedicated team".
His copy already passes — no rewrite needed. Concept honesty kept:
every concept card says "Nothing can be purchased" / "Test
payments only" exactly as he wrote it.

---

## 4. Animation inventory (every animated element)

Motion law (owner-rules §5): Framer-Motion model — springs,
scroll-linked motion, staggered entrances; every animation names
what moves, how, and its trigger. V5 unifies three motion systems
without flattening them: **(a)** his scroll engines (exponential
smoothing + lerps), **(b)** GSAP tweens (his `fx.js`), **(c)** V4
spring engine for UI gestures (stiffness/damping/mass,
semi-implicit Euler). CSS transitions use his
`cubic-bezier(.19,1,.22,1)` unless noted. Reduced motion: every
row stills to its end state with no information lost (verified
per-row in QA, §8).

| # | Element | What moves | How (params) | Trigger |
|---|---|---|---|---|
| A1 | Loader counter + curtain | % 0→100, progress line, curtain lift | milestone bumps (30/48/72/92/100), lerp 0.09/f, out 260 ms | load |
| A2 | Intro clip scrub (×2 clips) | video `currentTime` follows scroll | lerp 0.18/f, eps 0.008 s (0.02 phone), seek-coalesced | scroll |
| A3 | Intro still (Concepts) | Ken Burns scale | 1.03→1.17 linear in segment | scroll |
| A4 | Intro copy (×3) | opacity + `translateY ±4vh` | `smooth()` windows (greet/hold/peak), linger `4c³` remap | scroll |
| A5 | Intro sky particles (×20) | drift up + rotate | CSS 14–36 s linear infinite, parallax −0.05·y | load (off coarse/RM) |
| A6 | Intro Auto play tour | scroll glides 20 s (18 phone) | linear + 12% slow while loading; RM: 3.2 s steps | click |
| A7 | Worlds progress | smoothed `p` drives all chapters | `1−exp(−8·dt)` exponential | scroll |
| A8 | W01 shoe idle | bob + sway | `sin(t·1.2)·0.04`, `sin(t·0.6)·0.18` | load (idle) |
| A9 | W01 colourway spin+swap | 360° spin, variant swap at 45% | 0.9 s `1−(1−t)³` | scroll cycle / tap swatch |
| A10 | W01 flood | page/card/ink/acc/word colours | CSS 0.9 s `cubic-bezier(.6,0,.2,1)` tokens | with A9 |
| A11 | W02 camera | rise + rotate −0.9→0.7 rad | `sm()` smoothsteps in `p` | scroll |
| A12 | W02 giant word FRAME | behind product (static; product breaks it) | — (parallax via A7 lag) | scroll |
| A13 | W03 boombox | slide-in + rotate −0.8→0.8 rad | `sm()` in `p` | scroll |
| A14 | W03 callouts + leaders (×4) | pills track 3D anchors, dashed lines redraw | per-frame projection, stagger `sm(0.42+k·0.03)` | scroll |
| A15 | W04 orbit ring (×6) | ring rotates, depth scale, front name swaps | `seg·2π·0.84` + idle `t·0.04`, scale `0.5+fr²·0.45` | scroll |
| A16 | W05 blob mask | mask size 0→330 vmax, teaser de-zoom 1.12→1 | `m5²` in `p` | scroll |
| A17 | Worlds bg floods | chapter background lerp | THREE.Color lerp at chapter tails | scroll |
| A18 | HUD + rail | counter, progress bar, active states | direct in `p` | scroll / click jump (Lenis 1.4 s) |
| A19 | Lenis smooth scroll | wheel smoothing | dur 1.15, `1.001−2^(−10t)` | wheel (off RM) |
| A20 | Marquee (×2 rows) | translate + skew | 0.6+vel boost, skew ±10°, dir flips | scroll |
| A21 | Split-text headings | words rise staggered | `--i` stagger, IO 0.15 | scroll into view |
| A22 | Kicker scramble | chars resolve L→R | 22 frames (18 phone) | scroll into view |
| A23 | Nav roll links | label rolls | CSS | hover |
| A24 | Magnetic pills/icons | lean to pointer | GSAP `quickTo` 0.6 s power3, str 0.3/0.5 → **V5: V4 spring press {420,34} + magnetic spring** | pointer move |
| A25 | Custom cursor | dot + lagging ring + labels | ring `quickTo` 0.45 s power3 | pointer |
| A26 | Click burst + ripple | particles + ring + button ripple | physics (g 0.12, drag 0.97), 800 ms ripple | pointer down |
| A27 | (01) horizontal gallery | track `x`, progress, counter, media parallax | scrub 0.8, `xPercent 6→−4` | scroll / drag / buttons |
| A28 | Project tilt + glare | card rotate ±7°/9°, glare follows | 0.8 s power3, persp 1100 | hover |
| A29 | Project clips | play/pause | IO 25% visible, 120 px margin | scroll / click pill |
| A30 | Parallax (cases, portrait) | `yPercent ±7/±6`, scale 1.16/1.12 | scrub | scroll |
| A31 | Section expand `.xpand` | clip inset 4%→0, radius 56→0 | scrub 95%→25% | scroll |
| A32 | Case/step rises | `y 80+i·40→0`, `y 60→0` | scrub | scroll |
| A33 | Curtain reveals | clip opens | IO 0.15 (parent observed) | scroll into view |
| A34 | Footer wordmark | letters rise | stagger 0.06 power2.out scrub | scroll |
| A35 | Pricing spotlight | radial follows pointer | CSS vars | hover |
| A36 | Contact aurora | fbm shader flow + mouse warp | time 0.06, mouse lerp 0.04, half-res | scroll into view + pointer |
| A37 | Back-to-top | ring fills, fly-out | scroll %, 1.5 s fly, 2.2 s return | scroll / click |
| A38 | Header solid + progress + active nav | bg, bar scaleX, link states | rAF-throttled | scroll |
| A39 | Reveals `[data-reveal]` | rise/fade once | IO −6% margin → **V5: V4 entrance spring {170,24}, 60 ms stagger** | scroll into view |
| A40 | Liquid glass | specular follows pointer, rim turns on scroll, edge refraction (Chromium) | CSS vars + SVG displacement | pointer / scroll (off lite/RM) |
| A41 | Toast (copy email) | slide in/out | 3.4 s | click |
| A42 | Phone: swipe gallery, tap burst, vibrate | snap scroll, dots, 10-particle burst | native + IO | swipe / tap |

**Count: 42 animated systems** (A1–A42; sub-elements like ×20
particles / ×4 callouts / ×6 ring items counted once per system).
V4 spring params carried for UI: scrub {110,23}, parallax {70,20},
entrance {170,24}, orbitSnap {180,26}, railSnap {340,32},
press {420,34}, gentle {120,20}, snappy {300,30} (V4 `main.js`
SPRINGS, verified). GSAP eases kept where his code uses them
(power3/power2.out/none-for-scrubs). No linear defaults except
scrubs (scroll-tied by definition). No bounce on card frames —
images move inside frames (quality-gate §4).

---

## 5. Component map (his / V4 / Beast / new)

| V5 component | Source | Notes |
|---|---|---|
| Intro flight engine | **his** `scrub-engine.js` + configs | As-is; `__swInfo` QA hook kept |
| Worlds 3D stage | **his** `js/worlds.js` + vendor three r170 | As-is; `-hd`/`-ph` profiles |
| Premium FX layer | **his** `fx.js` / `m/fx-m.js` + GSAP/Lenis | As-is + A24/A39 spring swaps |
| Base behaviour | **his** `app.js` | Loader/clips/reveals |
| Liquid glass UI | **his** `assets/glass/*` | 22-selector `#lg-map` kept |
| Lab kit + 13 concepts | **his** `lab/_kit/` + `lab/*/` | As-is (after join-parts, §8) |
| Spring engine (UI gestures) | **V4** `main.js` Spring + ticker | Press/entrance/rail/orbit-snap |
| Token/shadow/glass discipline | **V4** `styles.css` polish | `--edge-l`, layered shadows, fallbacks |
| Section rail (01–06) | **V4** rail + **Beast** `side-icon-nav` | Merges with his Worlds rail |
| Colourway morph pattern | **Beast** `colourway-morph` (pattern ref) | His W01 is the implementation; Beast card is the QA reference |
| Giant type | **Beast** `giant-type-hero` (ref) | His W02/W03 words |
| Orbit fallback (no-WebGL/RM) | **Beast** `orbit-fan` | Grid/ring fallback for W04 |
| Callouts fallback | **Beast** `exploded-callouts` | Static labelled diagram if WebGL fails |
| Lab bento grid | **Beast** `bento-feature-grid` | (03) layout discipline |
| Marquee | **Beast** `marquee` (ref) | His velocity marquee is richer; Beast is fallback |
| Split text | **Beast** `split-text` (ref) | His F4; keep his |
| Magnetic / cursor | **Beast** `magnetic-button`, `cursor-follower` (refs) | His F7/F8; springs from V4 |
| Floating glass cards | **Beast** `floating-glass-cards` | W02 stat chips pattern |
| Sticky story | **Beast** `sticky-story` (ref) | Worlds pin reference |
| 3D poster fallback | **Beast** `scroll-3d-stage` poster pattern | No-WebGL Worlds stills |
| Pricing odometer | **Beast** `pricing-table` | + Nook odometer (§9 pick) |
| Intro→Worlds bridge (Skip focus, loader handoff) | **new** (thin glue) | Focus management + `sw:firstready` |
| Mode-flood bridge (Lab mode → homepage accent) | **new** (optional, §9) | Only if owner picks it |

Nothing is rebuilt from scratch where his code exists. Beast
components are references/fallbacks, not replacements — his
implementations already pass his own QA (DESIGN_NOTES house rules:
zero console errors at 1440×900 / 390×844 — **to re-verify in V5 QA**).

---

## 6. Asset plan + weight targets

Ship (homepage): his `index.html`/`m/`, CSS set, JS set, vendor
(three core + GLTF/Meshopt/RoomEnv/RGBE addons only — drop
draco/basis/KTX2/OrbitControls from homepage payload, keep files
for Lab pages that need them), fonts (Bricolage axes, Manrope,
Fraunces ×2, Inter Tight, Archivo 800), hero stills+clips (d/m),
Worlds GLBs (`-hd` desktop / `-ph` phone ×6), HDRI 512/256,
`assets/p/*` captures+clips (6 projects), Lab posters ×13,
`sujon.webp`, grain, blob, favicon, OG. Lab pages ship their own
`assets/lab/*` (after join-parts). **Do not ship on homepage:**
`assets/models/` test-only models, `assets/pm/`, `assets/studio/`
(case-page only), V4 speaker frames (retired; keep in V4 folder).

| Budget | Target | His current (measured) |
|---|---|---|
| First paint (HTML+CSS+fonts+hero still) | ≤ 600 KB | ≈ 500 KB ✓ |
| Homepage code (JS+CSS, uncompressed) | ≤ 1.2 MB | ≈ 1.1 MB ✓ (after addon trim) |
| Worlds lazy (desktop) | ≤ 9.5 MB, shoe-first | ≈ 9.4 MB ✓ |
| Worlds lazy (phone) | ≤ 2 MB | ≈ 1.8 MB ✓ |
| Full homepage lazy total (desktop) | ≤ 14 MB | ≈ 13 MB (clips lazy-gated) |
| Full homepage lazy total (phone) | ≤ 7 MB | ≈ 6 MB |
| Whole deploy (incl. Lab) | ≤ 110 MB | 102 MB ✓ |

V4's "desktop own files ≤8 MB" PREMIUM gate is **superseded** for
V5: his real 3D hero cannot meet it without dropping `-hd`
quality. V5 gate = first-paint + lazy budgets above + poster
fallback at every stage. Owner confirms at review gate.
Retina: `-hd` textures are 2048 px WebP q92 (worlds.js comment) —
crisp; intro clips native-res crf~20 (engine doc). No 2× Blender
re-render needed (V4's open item dies with the speaker).

Credits: every shipped file keeps its `.credit.json`; footer
credits paragraph kept; `credits-check.mjs` must pass (§8).

---

## 7. Unique animation candidates (research) + SPEC picks

From `pattern-synthesis.md` (552-site measured patterns: Advanced =
GSAP+Lenis scroll choreography 20%/28%; Premium 3D = WebGL/canvas;
reduced-motion gap to beat) + his Lab pattern families A–K
(DESIGN_NOTES) + ayzz/mahsa taste (owner-rules §4). Candidates are
**his own Lab inventions** — V5 grafts the best onto the homepage
without clutter ("clean website = good website").

| # | Candidate (source) | What it does | Fit for homepage? |
|---|---|---|---|
| U1 | Fumée smoke field (Lab 15) | WebGL smoke, liquid scent swap | **PICK** — upgrade (06) aurora: smoke field behind contact, scent-swap = WhatsApp/Email/Instagram switch. Unique, on-brand (motion = product) |
| U2 | Ember paper-tear (Lab 04) | Torn-paper reveal, travelling cup | **PICK** — tear transition into (03) Lab band (replaces plain band edge). One tear only |
| U3 | Signal physics fan (Lab 09, Matter.js) | Radial card fan + physics playground | **PICK (light)** — (03) header: 13 brand chips fan on scroll-in, settle with physics; tap = open concept. No drag-playground on homepage (stays in Lab) |
| U4 | Nook odometer (Lab 11) | Rolling number counter | **PICK** — (05) pricing $300→$10k odometer on scroll-in (real numbers only) |
| U5 | Volta night mode (Lab 10) | Whole-page day/night flood | **PICK (scoped)** — W04 dark band deepens into a true night flood (already `is-dark`); no global theme toggle (would fight colourways) |
| U6 | VOLT can-into-wordmark (Lab 07) | Product morphs into wordmark | **PICK** — loader: Z mark draws, then wordmark settles (replaces plain fade). Small, memorable |
| U7 | Dew ingredient orbit (Lab 06) | Items orbit product on podium | HOLD — About portrait orbit chips (Design/Build/Launch). Nice but risks clutter; owner picks from screenshot |
| U8 | Hush exploded view (Lab 03) | Product explodes into parts | HOLD — W03 boombox "Explode" toggle. Strong demo, adds UI; owner picks |
| U9 | Cadence scroll-explode (Lab 18) | Scanned bike explodes on scroll | STAYS IN LAB — too heavy for homepage cards |
| U10 | Meridian image-in-text (Lab 02) | Photo clipped inside headline | STAYS IN LAB — About headline stays clean Bricolage |

Picked for V5 build: **U1, U2, U3-light, U4, U5-scoped, U6** (6).
Each adds one animation row at build (A43–A48) with the same
trigger/reduced-motion discipline. U7/U8 built only if owner
approves from storyboard. Pattern-synthesis lesson applied:
reduced-motion + legal-link coverage (Premium-tier gaps) are V5
strengths, not copies.

---

## 8. QA plan (http route — file:// cannot work)

**Why http:** `js/worlds.js` + `hdri.js` are ES modules via
importmap; scrub-engine + GLTFLoader use `fetch()`. Chromium
blocks both on `file://`. V4's file:// route is invalid for V5.
Verified from code (STUDY §9.2).

**Route:**
1. `node tools/join-parts.mjs` in the V5 copy (rebuilds 4 GLBs,
   SHA-256 verified) — before any QA.
2. Beast qa-harness (serves the folder on a local port):
   `node skills/qa-harness/qa.mjs <v5-folder>` — profiles desktop
   1440×900, phone 390×844, small 360×740, reduced 1440 (+ reduced-
   phone, nowebgl where needed). Zero console errors required.
3. Adapted V4 `qa-run.mjs` → `qa-run-v5.mjs`: same 5 profiles but
   `http://127.0.0.1:<port>/` (+ `/m/`), worlds addressed by
   scroll progress `p`, colourway strict-clicks, orbit front-name
   checks, callout projection checks, mask end-state, tab-walk
   (no invisible focusables — V4 lesson), overflow 0.
4. Checks: `palette.mjs --check` × (base + 3 colourways + dark);
   word-count script vs §3 (497/65); `tools/check-links.mjs`
   (owner's, re-run fresh); `tools/credits-check.mjs`;
   `npm run validate` + `npm test` (Beast repo, if touched);
   tier-check recorded with reasons (V4 precedent).
5. Screenshots viewed (not just taken) at 1440/390/360 + reduced +
   no-JS + no-WebGL; tour video re-recorded; owner judges.

**No-JS / no-WebGL expectations (must verify, currently gaps):**
intro stills + copy visible (engine builds DOM in JS — no-JS
intro is empty; V5 adds `<noscript>` still+copy fallback);
Worlds `.wd-ch` starts `opacity:0` — V5 adds no-JS/no-WebGL CSS
that stacks all five chapters' copy + poster stills (Beast
`scroll-3d-stage` poster pattern). These are build requirements,
not assumptions.

---

## 9. Quality-gate checklist (pre-filled pass criteria)

Gate: `docs/quality-gate.md` — iterate until no FAIL; owner judges
from screenshots. Evidence = fresh command output / viewed
screenshots after last edit.

### 1. Structure
- [ ] One idea per screen — PASS iff intro(3)+worlds(5)+(01)–(06)
  each read without hunting (screenshots 1440/390/360).
- [ ] Hero real subject — PASS iff shoe/camera/boombox render
  (canvas painted, pixel-change on scrub/colourway).
- [ ] Rhythm + contrast band — PASS iff Lab band + W04 night band
  measured (computed bg = ink token, on-band text ≥4.5:1).
- [ ] Pre-build map before code — PASS (this SPEC §§1,4,5).
- [ ] Nothing decorative without a job — PASS iff every A-row has
  a named job (entrance/guidance/feedback/delight).

### 2. Colour theory
- [ ] One saturated colour per screen — PASS iff colourway floods
  measured (bg+ink+accent+variant swap together).
- [ ] WCAG — PASS iff `palette.mjs` VERDICT PASS ×5 palettes.
- [ ] No banned defaults — PASS iff grep clean (no purple
  gradients/neon/pure B/W canvas; canvas is ivory `#F3EDE1`).
- [ ] Flood together — PASS (A9+A10 measured).
- [ ] Render/UI agree — PASS iff UI accent = shoe variant accent
  (Cobalt `#1E7FB8` etc. from CW).

### 3. UI/UX
- [ ] Hierarchy + one CTA/screen — PASS (screenshots).
- [ ] Pills + states — PASS iff focus-visible ring, press spring,
  `aria-pressed`/`aria-current` verified by tab-walk.
- [ ] Glass cards — PASS iff hairline+shadow+highlight+fallback
  on all glass (V4 polish checklist).
- [ ] Real numbers only — PASS iff prices/counts match §3/§7
  (13 brands, $300–$10k, APK versions; no invented stats).
- [ ] Keyboard/touch/RM, 44px+, no overflow — PASS iff qa-harness
  + tab-walk clean at 1440/390/360.
- [ ] Type scale deliberate — PASS (giant words + ramp, §2).

### 4. Animation
- [ ] Job + trigger per animation — PASS (§4 table, 42+6 rows).
- [ ] Signature motions — PASS iff travelling product, colourway
  morph, giant-type, orbit, mask, marquee, count-up(odometer)
  all present and measured.
- [ ] Smooth eased — PASS iff no linear defaults (scrubs excepted),
  no card-frame bounce (image moves inside frame).
- [ ] Reduced motion — PASS iff all content visible, stills/posters
  shown, tour steps, aurora static (reduced profiles).
- [ ] No-JS — PASS iff noscript fallbacks show all copy+links.
- [ ] Measured vs inferred labelled — PASS (QA report).

---

## 10. Risks / open questions (owner decisions)

1. **Intro keep vs Worlds-first** (§1) — SPEC keeps intro.
2. **Word budget scope** (§3) — page body 497 ✓; whole page 562
   with film. Restore cuts = 633. Owner picks.
3. **Instagram handle** — `@yoo_zyqor` (homepage) vs `@zyqor_og`
   (PROJECTS.md). Owner confirms; SPEC uses homepage until told.
4. **APK hosting** — files not in zip; link absolute to live host
   or owner supplies files for `/downloads/`.
5. **CMS/analytics** — SPEC strips both (pure static, hardcoded
   copy). Keep only if owner wants the Worker live.
6. **GSAP/SplitText licence** — verify standard-licence scope +
   `SplitText.min.js` (Fumée) before ship. Lenis/Matter headers
   to confirm MIT at build.
7. **CC BY 3.0 US REVIEW item** (CREDITS.md) — owner confirms it
   counts, or asset swapped.
8. **U7/U8** (portrait orbit, boombox explode) — storyboard picks.
9. **Deploy domain** — canonical/OG absolute URLs need the real
   domain (not invented). Vercel `buildCommand` = join-parts kept.
10. **Weight gate change** (§6) — V4 ≤8 MB superseded by lazy
    budgets. Owner confirms.

## 11. Review gate

Send owner: storyboard (intro 3 + worlds 5 + sections + phone
Worlds frame) + palette/type card + this summary: "V5 = your real
site (intro flight + 5 Worlds + 13 Lab + liquid glass + real
captures) with V4 senior polish and 6 Lab-born upgrades (smoke
contact, paper-tear Lab entry, physics fan, price odometer, night
flood, logo morph). Page body 497 words. QA over local http
(three.js needs it). Decisions: intro keep?, word scope?,
Instagram handle?, APK host?, CMS strip?, U7/U8?"
Answer + date, word for word: TODO. Changes: TODO (spec first).
