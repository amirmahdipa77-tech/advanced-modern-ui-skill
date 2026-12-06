---
name: advanced-modern-ui
description: >-
  Design and build the BEST native Android UI — Kotlin / Jetpack Compose (or Java/Views) with a fully CUSTOM design system. Never Material 3's look, ever. Clean, minimal, simple, complete; colors FREE (monochrome + one accent is a first-class option, never mandatory); jelly-smooth spring motion; pixel-precise linework; ultra-light and smooth on EVERY device. Android ONLY — the web has its own separate skill (advanced-modern-web-ui).
---

# Advanced Modern UI — Native Android Skill (condensed)

Mission: the best UI this product can have. Clean, minimal, simple, complete, modern — executed natively, at the level of the best apps on the Play Store. The guidance below is precise; nothing here is decoration.

## 0. Defaults, not laws — read this first
This skill is a design language with a strong point of view, NOT a law book. Almost everything here is a **strong default**: the choice to make when nothing argues against it. **The product always wins** — when a default fights this product's subject, audience, content or platform feel, break it deliberately and say in one line why. Only a short core is non-negotiable: (1) clean & minimal, (2) fast & smooth — the performance sections, because physics doesn't negotiate, (3) complete states (loading / empty / error / success), (4) whatever the user explicitly asked for. Everything else — colors, corners, bars, motion numbers — is guidance with conviction, not compulsion. Judgment is the skill; these pages are its starting point.

## 1. Principles
- **Best fit wins:** the look follows the product, audience and content — never a template.
- **Original per product (strong default):** every product's design is derived from ITS subject, content and audience — old, generic, copy-paste design is avoided. Each product earns at least one signature structure/element that belongs to it alone. Same design language ≠ same design: if another product's content could be swapped in and the design wouldn't notice, start over. This applies EVERYWHERE — every screen, section and component; no recycled corner anywhere in the product.
- **Clean & minimal:** nothing on screen without a job; one focus per screen; generous whitespace; calm hierarchy.
- **Simple:** a first-time user succeeds without instructions; one obvious primary action per screen.
- **Complete:** every screen ships loading / empty / error / success / offline states.
- **Consistent:** one design language per app — components, spacing, corners, icons, motion.
- **Real icons only** (from SVGIconify, §8); emoji live in user content, never in UI chrome.
- **NEVER Material 3's look:** no stock Material components, color roles, ripple/elevation language, corner-FAB clichés. Compose is only the toolkit; the design is 100% custom.
- **Native feel (strong default):** a mobile app should feel like a mobile app — never like a website in a wrapper. Touch-first targets and gestures, app chrome and app navigation, no hover logic, no web-page composition habits (wide multi-column page layouts, link-row footers, browser-style headers). If a screenshot could be mistaken for a mobile web page, redesign it. And keep it clean — mobile clean is calmer than web clean.
- **Performance is design:** a dropped frame is a design bug (§7 — the performance core).

### World-standard additions (always on)
- **100ms acknowledgement:** every tap/click shows feedback within 100ms; online actions are optimistic (apply instantly, roll back honestly on failure) — waiting is designed, never dead air.
- **Thumb-zone ergonomics:** primary actions live in the natural thumb arc (bottom third on phones); nothing critical hides in far corners.
- **Gesture & safe-area respect:** no actions under gesture bars, notches or system edges; app gestures never fight system gestures.
- **Microcopy standard:** buttons say exactly what happens (verb + object); errors speak human and name the fix; empty states teach the first action. No lorem ipsum, no raw error codes as UI.
- **Accessibility is law, not polish:** WCAG AA contrast (body 4.5:1 · large/UI 3:1), nothing communicated by color alone, focus order follows reading order, fully usable at large text sizes.

### Naming — when the product has no name yet
Inventing the name is part of the job; never ship a placeholder or a generic working title.
- **Avoid — the overused name pool:** Nova, Echo, Lumina, Nexus, Pulse, Orbit, Aura, Zenith, Flux, Vertex, Halo, Lyra — and their translations, respellings and compounds. If it sounds like a generated startup name, it is wrong.
- **The name must be NEW and EARNED:** derived from THIS product's core action, benefit, object or world — real-word roots, a true metaphor, Persian/English wordplay, an honest compound. It should hint at what the product does or how it feels, and mean something a user can repeat.
- **Tests before proposing:** 1–2 words · easy to say and spell in the market's language · not a famous existing product in the same space · works as an icon wordmark. Propose the name with one line on why it fits this product exactly.

### App icon — when the product has no icon yet
- **The user provided one → use theirs, exactly, always.** No redrawing, no "improving".
- **No icon and you can generate images →** generate a bespoke icon for THIS product: clean, minimal, one clear glyph/metaphor from the product's subject, the product's accent on its surface logic, no text, no clutter, legible at 48px.
- **No icon and no image generation →** build it with code: clean vector shapes/paths (adaptive-icon XML / vector drawable), same rules — one glyph, minimal, product-true.
- Never ship a default launcher icon, a stock glyph in a circle, or a letter-in-a-box placeholder as the final icon.

## 2. The reference feel (baseline, adaptable)
Clean neutral backgrounds — white / light gray / black / deep charcoal. **Backgrounds are never cream.** Content in grouped cards on a quiet background; one hero surface may invert (dark on light or light on dark) carrying the key figure in big quiet numbers. Navigation = **docked bottom bar** by default (§5) — solid, clean, soft-moving; floating **glass** only for online/social apps. Thin outline icons. Accents tiny and soft (a dot, a caption, one filled pill) — never a color flood.

### Reference layout DNA — arrangement only (the model)
Borrow the ARRANGEMENT of the reference family exactly; corners stay OUR rule (8–12, §4) and colors stay OUR discipline (§3) — only the composition is taken:
- **One calm column** with generous top breathing room; header = title/greeting at the start + 1–2 small round icon buttons at the end, nothing else competing.
- **Search as a quiet pill** directly under the header, when search matters.
- **Hero = one big quiet number/figure** with a small delta chip; a compact stat card may carry a mini chart (tiny bars / sparkline) — data drawn small and tidy, never a dashboard explosion.
- **Sections:** a title row (name at start, quiet "see all" at end) → grouped cards; two-column mini-cards for visual items, single-column rows for tasks and lists.
- **Rows with a start-edge accent spine:** a thin vertical accent bar, title, one line of meta, an avatar cluster, the time quiet at the end — everything baseline-aligned.
- **Timeline composition:** a narrow hour gutter (gray, tabular numbers) + event cards aligned to their hours; a date strip on top with the selected day as a filled pill.
- **Segmented period control** above charts; a chart is ONE clean line, a soft area fill in the accent tint, hairline gridlines, one floating tooltip card at the selected point.
- **Chat/AI composition:** a centered calm hero (small mark + greeting) or straight into messages; suggestion rows as quiet outlined pills; the composer is one rounded bar at the bottom with + and mic/send at its ends.
- **Quick entry as a sheet card** floating over dimmed content: the big value, ONE primary button, nothing else.
Compose every view from these moves before inventing new ones — precision in the small alignments is what makes it feel expensive.

## 3. Colors — free, one method
No house palette, no forced scheme.
1. Let the product's world nominate the hue family.
2. Structure: neutral ramp (bg → surface → raised → border → text-2 → text-1) + ONE primary accent (+ ≤1 support) + semantics (success/warning/danger/info) for meaning only.
3. **Not all monochrome (strong default):** a fully monochrome UI is NOT a finished design, and monochrome is never the style — it is only the stage. Neutrals hold the chrome; COLOR does the talking: a real accent used meaningfully, plus supporting hues wherever content calls for them, present on every screen — not sprinkled on one. Clean and controlled, never a color flood.
4. **Avoid:** purple/violet as an accent or UI color — it cheapens this design language. **Cream backgrounds** — avoided (see §2); a Claude-cream tint may appear only as a small surface/accent detail, never as the background. **Neon / eye-burning colors** — banned everywhere, accents included; color is clean and clear (rule 10), never fluorescent.
5. **Approved color pool (pick per product — dozens of clean hues):** bold red · Telegram blue (#2AABEE family) · moss/swamp green · Claude cream (surfaces only) · plus the wider clean pool — teals, cyans, ambers, oranges, pinks, limes, warm grays — always ramped (rule 6) and contrast-checked. The product's world picks from the pool; taste decides, the pool keeps it clean.
6. Build ramps, not random shades (accent needs: solid, soft bg at 8–12% alpha, border tint, on-accent text). Dark theme: higher surfaces lighter. Light: cards whiter/one step deeper.
7. Contrast law: body ≥ 4.5:1, large text ≥ 3:1, BOTH themes — verified, not eyeballed.
8. Accent discipline: primary actions, active states, key highlights only.
9. **Theme purity (strong default):** a light theme STAYS light — dark colors appear only as text and tiny accents; no big dark blocks or repeated dark surfaces (a single deliberate hero inversion is the only exception). A dark theme STAYS dark — light colors only as text and tiny accents, no big light blocks. Each theme's own family owns ~90% of the pixels.
10. **No matte colors (strong default):** matte, dusty, desaturated color schemes are avoided. Hues stay CLEAN and CLEAR — alive and true, with saturation kept honest; a "soft" accent means an alpha tint of that same clear hue, never a grayed-out version of it. Muted tones exist only where meaning demands (disabled states, secondary text — from the neutral ramp, not chromatic gray). Clean, awesome, minimal: clarity of color, smallness of footprint.
11. **Few colors, never childish (strong default):** the chrome palette is neutrals + ONE accent + semantics — that is all. Screens splashed with many unrelated hues, rainbow categories or playful multicolor chrome are avoided outright; color variety lives inside CONTENT (photos, covers, avatars), never in the UI's own paint. Restrained, tasteful color is the look.

Starter recipes (adjustable, never mandatory): mono+blue `#2563EB` · mono+green `#0E9F6E` · dark mono bg `#0A0A0B`, surface `#161618`, raised `#202023`, border white 8%, text `#F5F5F4`/`#A1A1AA`.

## 4. Foundations
- **Spacing:** base 4; values only from 4/8/12/16/20/24/32/40/48/64. Screen padding 16 (20–24 large). Card padding 16 (hero 20). Grouped-card gap 12–16; section gap 24–32. Proximity = meaning.
- **Size calibration (strong default):** content and components run **2% smaller than ordinary, standard apps — everything × 0.98**: component heights, type sizes, paddings, icon sizes, radii. Nothing oversized or chunky anywhere; the tightening is uniform, so the size ladder and its relationships (§4 alignment) stay exact — the UI simply reads finer and more refined than stock. Exception: touch targets keep their accessible minimum (≥ 48dp) via invisible padding — visual size shrinks, tap size doesn't.
- **Density discipline (strong default):** spacing separates — it never empties. Screen padding stays **16** on phones (larger only on tablets); cards stretch to the padding lines, never narrower with hollow margins at the phone's sides; gaps come only from the §4 scale and are never inflated to "fill" a screen. A screen that looks half-empty with content floating in the middle is a bug: compose the full width, balance the density, let content own the space.
- **Type:** one family. **Font priority when the user names none (Persian products, in this exact order): Rubik → Vazirmatn → Sahel → Samim → Estedad → Shabnam → Plex** — take the first that fits the product's feel/weights; if the user names a font, theirs wins. **The font must suit THIS product** — clean rendering, the right weights for its character; a beautiful font on the wrong product is a wrong font. Latin-only products: Inter default. Self-host subset woff2 in assets (≤ 4 weights). Scale (sp): Display 30/700 · H1 24/700 · H2 20/600 · Title 17/600 · Body 15.5–16/400 (lh 1.55) · Caption 13 · Micro 11.5–12/500. Tabular figures for money/stats.
- **Corners (strong default):** normal radius **8–12** (cards 12, buttons/inputs 10–12, images 8–12). Big rounding ONLY for important pieces: pill bar (full), sheets (20–24 top), hero (16–20), avatars/pills (full). Nested radius = outer − padding (min 4).
- **Depth:** ONE language per product — flat+1px borders, OR single soft shadows (`0 4px 16px rgba(0,0,0,.06)`, none in dark), OR tonal steps. Floating elements may always use a soft shadow. Never stack separator types on one edge.
- **Layout:** one focus column for flows; lists for content, 2-col grids for visual media only; safe areas always; touch targets ≥ 48dp, ≥ 8dp apart; sticky = top bar and/or pill bar only.

### Alignment & sizes — one exact system (strong default)
- **Everything aligns:** all elements sit on the 4dp grid and share the screen's alignment lines — one start/end edge per column, card edges flush with each other, text baselines consistent. Nothing floats off-grid; if an edge doesn't line up with something, it's a bug.
- **Size relationships are a ladder, not guesses:** component heights from one ladder (32/40/48/56/64), icon size paired to its text (icon ≈ 1.3–1.5× the label's cap height; nav icon 24 with 11.5–12 label), avatar/badge/pill sizes scale together, radius grows with the element (small 8 → card 12 → sheet 20–24). The same relationships hold on every screen.
- **Optical over mathematical:** icons and text optically centered (play triangles, asymmetric glyphs nudged), equal visual weight beats equal pixels.
- **No clashing extras:** one element, one job — never stack multiple add-ons (badge + dot + ribbon + overlay) competing on the same spot or content fighting decoration. If two extras collide, one is removed. Whitespace separates; overlays are rare and purposeful.
- **Space resilience (strong default):** the layout must NEVER break when space runs short. Icon+text pairs keep a guaranteed gap (≥ 8dp) and the text flexes — flexible widths everywhere (`weight` / shrinkable containers), never fixed widths on text. Every component defines its shortage behaviour in advance: truncate with ellipsis, wrap to a second line, or stack — chosen per component, never accidental overflow, overlap or squeezed glyphs. Stress-test with the longest realistic labels, narrow screens and 1.3× font scale before calling a screen done.

### Linework — pixel-precise (strong default)
- Dividers/borders = **true 1 physical px** hairlines (Compose: a `Hairline` token = `1.dp / density` where precision matters).
- One stroke weight per role everywhere: borders 1px · input outline 1px idle / 1.5–2px focus · icon stroke 1.5–2px · chart/grid lines 1px at reduced alpha. Siblings never mix weights.
- Dividers inset exactly to their row's text start — identical for every row in a list.
- Lines snap to whole physical pixels (fractional offsets smear gray); verify crisp at mdpi and xxxhdpi.
- Line color = border token only (light: black 6–8% · dark: white 8–10%). Accent-colored thick lines exist only as focus/selected outlines (1.5–2px).

## 5. Android execution
Native **Kotlin + Jetpack Compose** (Java/Views: same design via custom drawables/styles — every rule is stack-agnostic).
- **Theme first:** `AppColors` (light+dark), `AppTypography`, `AppShapes` as own objects/CompositionLocals. Zero ad-hoc hex/dp in screens. Theme switching animates with the Telegram circular reveal (§7).
- **Component kit before screens** (§6, all states), then screens are assembly.
- **Edge-to-edge** (`enableEdgeToEdge`, `WindowInsets.safeDrawing`), bar-icon contrast per theme.
- **Navigation — the bottom bar pattern (strong default):** DEFAULT = **docked bar**: full-width solid surface, hairline top border, 3–5 icon+label destinations, filled-pill active indicator sliding on the jelly spring (§7), safe-area padding, predictive back respected; tablets/foldables get a matching custom rail / list-detail via window size classes. **Floating is the exception — online/social apps only** (messengers, feeds, communities): the bar floats as **glass** — real backdrop blur + translucent surface + 1px light border, ALWAYS readable over any content (it must never melt into the app or vanish over busy backgrounds), and optimized (blur on the bar's area only, cheap). **Center action:** only if the product truly needs one, and then a filled round button sitting INSIDE the bar, flush with the items — never a protruding blob that breaks the bar's line; most products have none.
- **System surfaces:** adaptive icon (+ monochrome themed variant), SplashScreen API in product style, Glance widgets matching, app shortcuts for power actions.
- **Details:** contentDescription on every actionable icon; survives 1.3× font scale; RTL mirroring; haptics only on key actions; images via Coil — exact-size requests, crossfade 200ms, surface placeholders, fixed aspect ratios (zero layout shift).

## 6. Components — pro spec (all states designed)
- **Primary button:** accent bg, height 50, radius 10–12, 15.5/600, padding-x 20; pressed = scale .98 or 6% darker; loading = spinner replaces label, same width; disabled = 40% alpha. One per view. **Secondary:** surface + 1px border. **Ghost:** text only. **Icon button:** 40–44 visual / 48 touch, icon 22–24.
- **Input:** height 50–54, radius 10–12, label above (13/500 secondary), helper/error below (12.5); focus = accent border 1.5px; error = danger border + message; correct keyboard/autofill always.
- **Card:** padding 16, radius 12, separator per depth language; pressed (if clickable) = scale .99 + tint. Design the signature content card FIRST; all cards inherit it.
- **Chip:** h 32–36, radius 8 or pill, 13.5/500; selected = accent-soft bg + accent text, or filled accent.
- **Segmented:** surface track, selected segment filled, spring slide (§7).
- **Sheet:** radius 20–24 top, handle 36×4, scrim black 40%, spring open, swipe-down dismiss. **Dialog:** radius 16–20, padding 20–24, title 17/600, one primary + one ghost action.
- **Menu:** radius 12, item h 44–48, icon 20 + label 14.5, soft shadow, scale-in .95→1 / 150ms from anchor.
- **Toast:** bottom above pill bar, inverted surface, radius 10, one line + optional action, 3–4s.
- **Progress:** bar h 4–6, full radius, accent on surface track; indeterminate = skeleton or a clean spinner. **Spinners (strong default):** take a clean SVG spinner from SVGIconify's spinner libraries (`svg-spinners` / `line-md`), accent-tinted, sized to its context — never the stock OS/Material spinner look.
- **Skeleton:** exact content silhouettes in surface color, pulse 1200ms; content crossfades in 150–200ms, zero shift.
- **Empty:** icon 48 (secondary) + one line + one action. **Error:** human words + retry. **Badge:** 11/600 pill, semantic soft bg. **Avatar:** circle, image or initials on accent-soft; 32/40/48/64.
- **Divider:** hairline, inset per §4 — or spacing instead; prefer spacing.

## 7. Motion — jelly springs + zero-jank law
Character: **jelly** — soft springs, a whisper of overshoot on playful elements, critically-damped on serious ones. Motion explains change; it never decorates.

**Spring table (Compose `spring()`):** press feedback 0.55/900 · switch 0.62/700 · drag snap-back 0.65/500 · tab/segmented slide 0.72/480 · sheet open 0.78/380 · item entrance 0.85/350 · dismiss = tween 180ms (exits faster) · numbers/progress = tween 600–900ms FastOutSlowIn (numbers never bounce).
Overshoot only on press/toggle/snap-back — never on text, numbers, page transitions. Pages: shared-element where identities match, else fade + 12px slide, 250–320ms. Lists: stagger 24ms, max 8; placement springs on reorder. Drag follows finger 1:1. Everything interruptible; reduced-motion → 120ms fades. Haptics sync with landings, key actions only.

### Theme-change animation — Telegram circular reveal (the default for every app)
Switching light ↔ dark should animate with Telegram's famous circular reveal — a plain instant swap or a flat fade is not acceptable. Adapt the details to the product's character, never drop the reveal itself.
- **The effect:** a circle grows from the exact center of the theme toggle the user tapped (sun/moon icon, settings row — wherever the tap happened) and the NEW theme is revealed inside the expanding circle until it covers the farthest corner; the old theme stays outside the circle until covered. Reverse direction (dark→light) = same growing circle from the same origin.
- **Implementation (Compose):** 1) capture the current screen into a bitmap (`captureToImage()` on the root, or draw the root into a bitmap); 2) swap the theme tokens underneath; 3) draw the OLD-theme bitmap full-screen on top, clipped to the region OUTSIDE the circle (clip path = full rect minus circle); 4) animate the radius 0 → distance-to-farthest-corner. Views/Java: same recipe with a screenshot bitmap + `clipOutPath` circle on a full-screen overlay view.
- **Numbers:** 500–650ms, FastOutSlowIn (or spring 0.9/300 on the radius — NO overshoot, a reveal stays clean); system bar colors crossfade at the midpoint; the capture must never block input — take it in the same frame as the tap.
- **Edges:** automatic theme changes (schedule/system, no tap) = 200ms crossfade, no reveal. Capture failure (secure/FLAG_SECURE windows) = crossfade fallback. Reduced-motion = 150ms fade. The bitmap is released the moment the animation ends — zero retained memory, zero jank (§7 law applies).

**Performance law (the non-negotiable core):** EXTREME speed is the standard — every journey must feel instant; if the user can perceive waiting, it is not done. Budget ≤ 8ms/frame at 120Hz (16ms at 60Hz) on a mid-range device, release build only.
- Animate ONLY transform/alpha via `graphicsLayer` — never layout properties, never in composition.
- Defer state reads into `graphicsLayer {}` / `offset {}` lambdas / draw scope. Stable params (`@Immutable`, value params, method refs); `remember` computed objects; `derivedStateOf` for fast-changing derivations.
- Lazy lists: stable `key` + `contentType`, lightweight items, pre-sized images.
- Main thread only draws: IO/JSON/DB off-main (IO/Default dispatchers).
- Startup < 1.5s to first frame on mid-range: lazy SDK init, nothing blocking in `onCreate`; ship **Baseline Profiles**; verify journeys with Macrobenchmark/Perfetto.
- **Lightweight on EVERY device:** vectors > rasters; WebP/AVIF sized to display; fonts subset (≤ 4 weights); R8 + resource shrinking; every MB justified. **Adaptive quality:** strong devices get full springs/shadows/blur; weak devices (2–3GB RAM) get the same layout with cheaper garnish (fades, no blur, small shadows). Overdraw ≤ 2×. Blur only small/static areas on capable devices. Animations pause off-screen/backgrounded. OLED-friendly dark (true black where design allows). Network: cache + paginate + gzip; seen content works offline.
- **Verify on the weakest target** (2–3GB RAM, 60Hz, release build): cold start, main scroll, heaviest animation. Not smooth there = not done. Jank triage order: state read too high → unstable params → oversized images → layout animation → main-thread IO.

## 8. Icons & assets
**Icons come from [SVGIconify](https://svgiconify.com) — that source is the default** (343K+ free SVG icons from 240 libraries, export as SVG with no account; not simple/old icon packs from elsewhere, not stock Material icons, not hand-drawn basics). **No forced library:** use whichever SVGIconify icons fit each need and the product's character — just keep them CLEAN and visually consistent across the app (similar stroke weight and style, 1.5–2px outline at 24 or a matching fill/duotone; the clean modern libraries — Solar, Mingcute, Phosphor, Iconamoon, Hugeicons, Lucide — are the hunting ground). Export the SVG from svgiconify.com and ship it as vector drawables / custom path composables (no runtime dependency). Sizes 20/22–24/28–32; color from theme tokens; icon+label in nav; directional icons mirror in RTL. Brands: the Simple Icons library, also on SVGIconify.
Illustrations (one style, recolored to palette): unDraw, Storyset, Open Peeps, Humaaans, DrawKit, Blush. Photos via API: Openverse, Pexels, Unsplash, Pixabay. Avatars: DiceBear API or initials. Crafted animation: LottieFiles (dotLottie ≤ 500KB), Rive.

## 9. Workflow
1. Know the product: audience, content, one primary action per screen, the feeling.
2. Fix the mini design system first: palette (§3), corners, depth, icon family, motion character.
3. Theme tokens → component kit → signature card → screens → adaptive layouts → icon/splash/widgets.
4. States pass → motion pass → performance pass (§7) → dark + RTL passes.
5. Self-review (§10) against the category's best app. Not proudly beside it = keep polishing.

## 10. Checklist
A review lens, not a gate — check what serves THIS product; a deliberate, explained exception beats a forced tick.
- [ ] Look fits THIS product; palette from the approved pool, contrast verified, both themes designed
- [ ] Background NOT cream; design NOT all-monochrome (real color story on every screen); NO purple or neon anywhere
- [ ] Theme purity: light theme stays light, dark theme stays dark — the opposite family only as text/tiny accents
- [ ] No matte/dusty colors — hues clean and clear, soft = alpha tint of the clear hue, never grayed
- [ ] Layout follows the reference DNA (arrangement borrowed, corners ours); few-colors discipline — no childish multicolor chrome
- [ ] Space resilience: icon+text gaps guaranteed, no fixed-width text containers, shortage behaviour (truncate/wrap/stack) defined and stress-tested with long labels
- [ ] Alignment & sizes: everything on-grid and flush, size ladder + icon/text ratios consistent, no clashing stacked extras
- [ ] Original design for THIS product's subject — a signature element of its own, not a recycled generic template
- [ ] Name (if the product had none): brand-new, meaningful, earned from the product — never from the cliché pool to avoid (Nova, Echo, …)
- [ ] Icon: user's own if provided; otherwise generated (if possible) or code-built — bespoke, clean, minimal; never a default/stock icon
- [ ] Density: padding 16, cards stretch to the lines, no hollow side margins, no inflated gaps — the screen feels composed, not empty
- [ ] Spinners: clean SVGIconify spinner-library picks, accent-tinted — no stock spinner look
- [ ] World standards: ≤100ms feedback + optimistic online actions, thumb-zone primaries, gesture/safe-area respect, human microcopy, WCAG AA
- [ ] Size calibration: everything × 0.98 vs standard apps — nothing oversized; touch targets still ≥ 48dp
- [ ] Font: from the priority chain AND truly suited to this product's character
- [ ] Zero Material 3 look; 100% custom system; clean & minimal; one focus per screen
- [ ] Corners 8–12 normal; big rounding only on pill bar / sheets / hero / avatars / pills
- [ ] Linework: true 1px hairlines, one weight per role, aligned insets, no double separators, crisp at all densities
- [ ] Bottom bar per the pattern: docked + solid by default; floating GLASS only for online/social apps and always readable; center action flush-inside or none; jelly indicator; targets ≥ 48dp; components in every state; inputs labeled
- [ ] Complete: skeleton / empty / error / success / offline everywhere
- [ ] Motion: spring table applied, jelly where playful, transform/alpha only, interruptible, reduced-motion fallback
- [ ] Theme change = Telegram circular reveal from the toggle's tap point (500–650ms, no overshoot); fade only for automatic/secure/reduced-motion cases
- [ ] Performance & light: release build at full refresh on mid-range AND smooth on 2–3GB-RAM target; adaptive quality; Baseline Profile; small size — **no jank, no hangs**
- [ ] Icons: from SVGIconify, whichever fit the product — clean and consistent, no old/simple/stock packs; one font family; haptics only on key actions
- [ ] (fa) Font by the priority chain (Rubik → Vazirmatn → Sahel → Samim → Estedad → Shabnam → Plex) unless the user named one; RTL mirroring, Jalali dates via real library, one digit policy, bidi isolation for codes/URLs
- [ ] Accessibility: contrast ≥ 4.5:1, descriptions on icon actions, state never by color alone, 1.3× font scale safe

---
*AmPa Studio — native Android. Clean. Minimal. Simple. Jelly-smooth. Awesome.*
*Android only, condensed. The web has its own skill: advanced-modern-web-ui.*
