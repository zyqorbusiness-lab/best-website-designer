# Zyqor Studio Portfolio V5 "Beast Merge" — QA Report (Child B, 2026-12-05)

**Verdict: NOT declared done/premium. Owner judges from screenshots + tour video (Beast quality rule).**
Build root: `~/workspace/zyqor-studio-portfolio-v5/` · Deploy root: `site/` · Plan: `SPEC.md` (Child A) · Study: `STUDY.md`
Owner source and V4 were only read, never modified. All writes are inside `zyqor-studio-portfolio-v5/`.

---

## 1. What was built

V5 = owner's real site (two builds `/` + `/m/`, intro flight + Worlds + (01)–(06) + Lab + subpages) **plus** a V4 senior-polish layer and 6 Lab-born upgrades, with copy cuts, AA fixes, real-data fixes and fallbacks. His cascade order is untouched; V5 loads last.

**New files:** `site/v5-polish.css` (tokens, shadows, glass fallbacks, rail, U1–U6 styles, no-WebGL stacked Worlds), `site/v5-springs.js` (V4 spring engine: press/entrance/rail/fan/odometer/scent/loader-settle, intro inert sync), QA scripts `qa-run-v5-file.mjs`, `qa-verify-v5.mjs`, `qa-verify2-v5.mjs`, `word-count-v5.mjs`, `tour-video-v5b.mjs`, results JSONs, `qa-screenshots/`, `portfolio-v5-tour.mp4`.

**Edits to his files (all inside the v5 copy):**
- `tools/join-parts.mjs` run after full read: 5 GLBs rebuilt (stride-d, volta, chair-d, talus-d + camera already in place), glTF v2 headers verified (magic + length == file size). `tools/parts.json` trimmed to the 5 site entries; flight-helmet staging removed (not portfolio). Re-run is idempotent (`0 rebuilt, 5 already in place`).
- CMS/analytics stripped from all 41 HTML files; `assets/analytics.js` + `assets/cms/` deleted; 14 `data-cms` attrs removed. Copy stays hardcoded. (Privacy page claim "no analytics" is now true.)
- Copy cuts (SPEC §3): (01) note cut, (03) note cut (desktop), W02 note → visually-hidden (screen readers keep it), intro scene-2 body → "Five live sites. Five 3D worlds. Thirteen Lab brands. All live." and tag "14 Lab concepts" → "13 Lab brands" (both configs). Mobile (03) note kept (it adds "Nothing is for sale", not a duplicate).
- Instagram `@yoo_zyqor` → `@zyqor_og` (task: owner's known account; `?xtok=` token not carried). **Discrepancy noted:** his live site + source say `@yoo_zyqor`; PROJECTS.md + task say `@zyqor_og`. Owner to confirm which handle ships.
- Email `zyqorbusiness@gmail.com` + WhatsApp `+91 95479 08593` already correct in source, verified everywhere.
- BoloFlow APK: recorded absolute URL `https://zyqor-studio-portfolio.vercel.app/downloads/1-BoloFlow.apk?v=1.13.53` **404s today** (check-links, 2026-12-05) → reverted to his relative `/downloads/...` paths. Both APKs (BoloFlow + Driftwing) are **owner-supply hosting**; no URL invented. Driftwing Play + Daymark live links kept.
- `img[data-lsrc]` gif placeholders → real `src` (38 imgs) so no-JS shows images.
- Palette AA fixes: Cobalt UI accent `#1E7FB8` → `#0D6DA1`, Blush `#D9645A` → `#B3423A` (palette.mjs FIX values; shoe swatch colours unchanged), gold leaders/dots + focus ring → deep ochre `#8A5F1C`, phone initial colourway aligned to desktop Cobalt, phone buy button uses `--cw-acc-ink`.
- `js/worlds.js`: faded chapters get `inert` + `aria-hidden` tracking opacity (focus parity).
- HTML hooks (desktop + mobile homepages only; Lab/subpages as-is): polish CSS/JS wired, `<noscript>` intro fallback (real stills + his config copy + CTAs) + Worlds stacked layout, Stride poster for no-WebGL, section rail (01)–(06) (desktop), paper-tear into (03), 13-chip Lab fan, price odometer spans, contact smoke + scent switch.

**6 unique picks (SPEC §7): all 6 implemented in light form** — U1 Fumée smoke contact (smoke blobs + WhatsApp/Email/Instagram scent switch highlighting the matching way), U2 Ember paper-tear into (03) (one SVG tear, IO + slide reveal), U3 Signal fan light (13 chips fan/settle via springs, no Matter.js), U4 Nook odometer ($300 / $10k count-up, real numbers only), U5 Volta night flood scoped (`.wd.is-dark` deepened to `#0F2E2A` + vignette, Worlds pin only), U6 VOLT logo morph (loader Z draw kept + wordmark settle + spring on mark). None skipped. U7/U8 holds (portrait orbit, boombox explode) not built — owner approval needed per SPEC §10.

## 2. Quality gate (docs/quality-gate.md) — item by item

Evidence: screenshots in `qa-screenshots/` (viewed, listed in §6), command outputs below. QA ran on **file://** (sandbox Chromium cannot reach 127.0.0.1/localhost — `ERR_CONNECTION_REFUSED` probed on 3 hosts; `--allow-file-access-from-files` lets ESM/fetch/GLB run so Worlds 3D really renders). Live-server behaviour is therefore **not** verified here.

### 1. Structure
- One idea per screen; reads top-to-bottom — **PASS** (his structure kept; screenshots top/worlds/sections).
- Hero has a real subject — **PASS** (3D shoe/camera/boombox/orbit in Worlds; intro stills/clips; `desktop-1440-w01.png`, `w05.png`).
- Section rhythm + contrast band — **PASS** (pine bands (03)/(05)/(06), dark W04; screenshots).
- Pre-build map before code — **PASS** (`SPEC.md` §1–§11 locked before build; this report is the as-built record).
- Nothing decorative without a job — **PASS** (V5 additions are nav/proof/feedback only; smoke is contact-scoped).

### 2. Colour theory
- One saturated colour per screen — **PASS** (colourway floods; `w01-blush3.png`).
- Palette passes WCAG — **PASS** (verdicts in §3; all 4 palette.mjs checks PASS + 8 explicit pairs PASS).
- No banned defaults — **PASS with note** (tier-check: 3 red flags, **identical to owner's source**: pure white bg somewhere in Lab pages, card-bounce scale, large shadow — all pre-existing, none introduced by V5; V5's one new flag, an em dash in the no-WebGL note, was fixed and re-checked).
- Colourway switches flood together — **PASS** (DOM-click Blush: `--cw-acc #B3423A`, pressed state, flood screenshot).
- UI accent from subject — **PASS** (his system kept; only lightness darkened for AA, hue/chroma kept).

### 3. UI/UX design
- Instant hierarchy, one primary CTA/screen — **PASS** (his design; screenshots).
- Pill buttons + visible states — **PASS** (press springs verified via code + scent click state; focus ring deep-ochre AA).
- Cards one idea; glass hairline/shadow/highlight/solid fallback — **PASS** (polish shadows + `@supports` solid fallbacks + reduced-transparency).
- Real numbers only — **PASS** (odometer animates his $300/$10k only; no invented stats anywhere).
- Keyboard/touch/reduced-motion; 44px targets; no overflow 390/360 — **PASS** (overflow 0 in all 6 profiles; rail/fan/scent targets ≥44px; inert parity verified; reduced profile screenshots still).
- Deliberate type scale — **PASS** (collapsed ramp tokens in polish; giant AERO/FRAME/LOUD kept).

### 4. Animation
- Every animation has job + trigger — **PASS** (inventory §7: A1–A42 his + A43–A48 V5, each with what/how/trigger).
- Signature motions — **PASS** (travelling product, colourway morph, giant type, marquee, orbit, count-ups all present in his code + V5 odometer).
- Smooth/eased, no card-frame bounce — **PASS** (his eases + V4 springs; press uses CSS `scale` so GSAP magnetic transforms compose).
- Reduced motion stills, nothing lost — **PASS** (reduced-1440 profile: content visible, springs snap, smoke/tear stilled).
- No-JS shows all content — **PASS** (nojs profiles: intro fallback 3 stills loaded, Worlds stacked opacity 1, loader hidden, sections visible).
- Measured vs inferred labelled — **PASS** (this report: file:// + swiftshader timing labelled; fps on real hardware **not** claimed).

**Gate result: 21/21 PASS on file:// evidence.** Final gate is the owner's judgement from screenshots/video — not claimed here.

## 3. Colour evidence (palette.mjs, run 2026-12-05 after fixes)

```
Base #F3EDE1,#17423C,#8A5F1C → VERDICT PASS (9.58 / 4.64 / 4.82 / 4.82)
Cobalt fixed #E1EAEF,#0E3550,#0D6DA1 → VERDICT PASS
Blush fixed #F2E8E3,#5A2A2A,#B3423A → VERDICT PASS
Dark band #17423C,#F3EDE1,#D9B56A → VERDICT PASS
Explicit pairs: Cobalt label 4.84 PASS · Blush label 5.28 PASS · Night label 5.27 PASS
Night ink-on-card 11.41 PASS · focus deep-ochre 4.82 PASS · leader on W03 BG 4.37 PASS
muted 5.18 PASS · ivory on U5 night flood 12.47 PASS
```
Before fixes: Cobalt label 3.77 FAIL, Blush label 3.35 FAIL, ochre focus/leaders 2.88/2.61 FAIL — all fixed above. Night Run kept (`#F0645A`).

## 4. Copy evidence (`node word-count-v5.mjs`, V4 counting rule)

- Page body (Worlds + (01)–(06)): **489 words** (SPEC target 497, gate ≤500 — PASS; −8 vs SPEC is counting-method difference, itemised in script output).
- Intro film titles+bodies: **67** raw (65 excluding the two price tokens `$300,`/`$10k`, matching SPEC's 65).
- Cuts verified in code: both notes gone, W02 note `sr-only`, intro fixed, banned-word scan clean (`[]`).
- No card line touched. Fallback-only text (noscript/nogl note) excluded from counts, like SPEC excludes UI chrome.

## 5. Weight (SPEC §6 budgets)

- Deploy folder `site/`: **112.7 MB** (883 files) incl. **19.7 MB build-time `.part` inputs** → runtime-served ≈ **93 MB**. SPEC budget ≤110 MB: **over by 2.7 MB as a folder** (parts included). Recommendation (owner call): add a post-join cleanup to the Vercel build (`find site -name '*.part*' -delete` after join) or accept — V5 did not silently change `vercel.json`.
- First-paint estimate (desktop, uncompressed): HTML+CSS 149,598 B + preloads (hero still 120,590 + 2 fonts 151,832) + other first-paint fonts 119,296 ≈ **541 KB ≤ 600 KB PASS** (wire size lower with compression).
- Code: HTML+CSS 150 KB + JS 113 KB + vendor (three/GSAP/Lenis lazy) — within SPEC code budget spirit (his 1.1 MB + 28 KB V5).
- Lazy already in place: Worlds GLBs/HDR load on approach, clips `preload="none"`, images `loading="lazy"`. Kept-but-possibly-unused candidates (test models, vendor Draco/Basis, `.part` duplicates) documented, **not deleted** on weak evidence (dynamic model loading makes ref-counting unreliable).

## 6. QA runs (all 2026-12-05, sandbox Chromium + playwright-core)

- **http route attempted first:** Node static server on 127.0.0.1:8765 → `ERR_CONNECTION_REFUSED` on all profiles; probed 127.0.0.1/localhost/[::1] — sandbox net isolation. Fell back to file:// per task step 6 (honest limit).
- **file:// profiles (1440 / 390 / 360 / reduced / no-JS desktop+phone):** overflow **0 everywhere**, console errors **0**, pageerrors **0** (JS profiles). Worlds renders real 3D (shoe/camera/boombox/orbit screenshots). Loader exits, rail activates after Worlds (current = contact at end), fan in, odometer settles `$300|$10k`, scent switch sets `data-scent=wa`.
- **Worlds scroll-through:** chapters 1–5 activate in order, dark from W04, overflow 0. Inert parity verified (inert exactly tracks chapter opacity). Colourway Blush verified via DOM click (Playwright locator click times out because his frame loop keeps the card moving — "stable" check; DOM click through his real handler is the evidence).
- **Tear bug found + fixed:** Chromium IO reports ratio 0 for fully clip-pathed boxes → reveal changed to inner-SVG slide; re-verified `is-in: true`.
- **Tour video:** `portfolio-v5-tour.mp4` — 28 frames, 14.0 s, 960×540, stepped capture (software-GL screenshots ~5 s each; mid-frame viewed). Motion timing on real hardware **not** represented.
- **Screenshots viewed:** desktop top, W01/W02/W04/W05, Blush, no-WebGL stack, work/lab/pricing/contact(+scent), phone top, tear, pricing-end, final top/lab, tour mid-frame. (Pricing/work frames catch his reveal/scramble mid-animation — timing, not defects.)
- **Links (`tools/check-links.mjs`):** external **15/15 LIVE** (Ferneau/Fizzly/Stillroom/Hotcoal/Driftwing/Daymark/WhatsApp/Instagram `@zyqor_og`/CC/Khronos/portfolio). Internal 194 checked; only missing = 6 APK `/downloads/` paths (owner-supply, see §1).
- **Credits (`tools/credits-check.mjs`):** V5 fail 129 vs source fail 143 — **pre-existing owner state** (25 no-credit, review licences, missing `changes` keys). V5 added **zero** new assets. CC BY 3.0 US REVIEW item still needs owner confirm.
- **Tier-check:** features = full premium set (three/gsap/lenis/HDRI/PBR/shader/glass/configurator…); verdict FAIL is the whole-folder budget artifact (110 MB multi-site deploy vs 8 MB per-site budget) + 3 pre-existing flags identical to source. SPEC §6 budgets are the applicable gate (§5).

## 7. Animation inventory as-built (what / how / trigger)

His A1–A42 (SPEC §4 table) are as-built in his code, unchanged except A24/A39 spring swaps. V5 additions:

| # | Element | What moves | How | Trigger |
|---|---|---|---|---|
| A43 | U1 smoke contact | smoke blobs drift; way highlight | CSS 18–28 s drift (RM off); scent buttons set `data-scent` | load / tap |
| A44 | U2 paper-tear | torn edge slides into (03) | IO 0.01 + transform 1.1 s `cubic-bezier(.76,0,.24,1)` | scroll into view |
| A45 | U3 fan chips | 13 chips fan + settle | entrance spring {170,24}, 45 ms stagger | scroll into view |
| A46 | U4 odometer | $300 / $10k count up | gentle spring {120,20} to real targets | scroll into view |
| A47 | U5 night flood | W04 bg deepens + vignette | CSS scoped `.wd.is-dark` | scroll (with A17) |
| A48 | U6 loader settle | wordmark tracking + mark scale | CSS 1.2 s + gentle spring | load |
| A24′ | Press (V5 half) | buttons scale 1.02–1.06 / tap 0.94–0.97 | press spring {420,34} via CSS `scale` (GSAP magnetic kept) | hover/focus/tap |
| A39′ | Entrances (V5 half) | `[data-reveal]` rise | entrance spring {170,24}, 60 ms stagger via CSS `translate` (his opacity kept) | scroll into view |
| — | Section rail | indicator glides 01–06 | railSnap {340,32} | scroll |
| — | Focus parity | inert/aria-hidden follow opacity | worlds.js frame + springs rAF (intro, IO-gated, parked) | scroll |

Measured (file://): chapters, colourway, inert, fan, odometer, scent, tear, rail. Inferred/not measured: 60 fps on hardware, Safari/iOS, screen-reader pass, live-server timing.

## 8. Components (his / V4 / Beast / new)

Per SPEC §5: **his** — intro engine, Worlds stage, FX layer, app.js, liquid glass, Lab kit + 13 concepts. **V4** — spring engine + ticker, token/shadow/glass discipline, section rail pattern. **Beast** — `side-icon-nav` (rail), `colourway-morph`/`giant-type-hero`/`orbit-fan`/`exploded-callouts`/`bento-feature-grid`/`marquee`/`split-text`/`magnetic-button`/`cursor-follower`/`floating-glass-cards`/`sticky-story`/`scroll-3d-stage`/`pricing-table` as references/fallback patterns (his implementations ship). **New** — polish layer glue (rail wiring, tear, fan, odometer, scent, fallbacks, inert sync). Nothing rebuilt where his code exists.

## 9. Honest shortfalls / not verified

- **Live http behaviour not verified** (sandbox cannot reach localhost). Deploy to Vercel preview and re-check before calling it live.
- **Real devices / Safari / iOS / screen readers not verified.** Tab-walk verified by inert state, not a full keyboard walkthrough recording.
- **60 fps not measured** (swiftshader software GL). Worlds GLB payloads are his; phone Worlds budget relies on his `-ph` profiles.
- **APK downloads 404/missing** until owner supplies hosting (BoloFlow recorded URL dead; Driftwing path has no file).
- **Instagram handle conflict** (`@yoo_zyqor` in his site vs `@zyqor_og` shipped per task) — owner must confirm.
- **GSAP/SplitText licence scope, CC BY 3.0 US credit** — still owner-confirm items from STUDY §10.
- **Folder weight 112.7 MB** vs SPEC 110 MB (parts included; §5 recommendation).
- **Credits-check FAILs pre-existing** (129) — owner repo state, not V5-introduced; worth a cleanup pass.
- Tour video is stepped (28 frames), not smooth motion evidence.
- `npm run validate`/`npm test` N/A — Beast repo untouched (only its palette/tier scripts executed).

## 10. Owner decisions pending

Intro keep vs Worlds-first · Instagram handle · APK hosting (both) · deploy domain for canonical/OG · parts-cleanup in build · GSAP/SplitText licence · CC BY 3.0 US · U7/U8 holds · **premium verdict from screenshots/video (this report + `qa-screenshots/` + `portfolio-v5-tour.mp4`)**.
