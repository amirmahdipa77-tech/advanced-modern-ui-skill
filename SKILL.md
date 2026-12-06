---
name: advanced-modern-ui
description: >-
  Design and build the BEST possible UI for each product — modern, clean, minimal, simple and complete, with total creative freedom. Android first (native Kotlin / Jetpack Compose with a fully CUSTOM design system — never stock Material 3 looks, never Material 3 visual language) AND the web, in the SAME design language (this skill covers both — never split them): web-native execution, Core-Web-Vitals fast, with the web's famous clean animations. Load this skill for ANY UI work. Colors are FREE — no fixed palette, no forced scheme: monochrome (white/black/grays) + one accent is one strong option, full color is another; pick what fits THIS product, cleanly. Motion is jelly-smooth spring physics, engineered to never jank or hang. Linework (borders, dividers, strokes) is pixel-precise. Apps are ultra-light and smooth on EVERY device, low-end included. Corners restrained (8–12 normal radius). Floating pill bottom bar, grouped cards, generous whitespace, quiet confidence.
---

# Advanced Modern UI — Design Skill (v2)

Your only mission: **produce the best UI this product can have.** No locked palette, no locked style — every product gets the look that fits IT, executed cleanly and completely. The constants are quality: **clean, minimal, simple, complete, modern, and buttery-jelly smooth** — the level of the best apps on the Play Store, Telegram, Linear, Stripe, Apple.

---

## 1. Principles

- **Best fit wins.** Dark or light, monochrome or colorful, quiet or bold — decide from the product, its audience and its content. A banking app, a music player and a game must NOT look alike.
- **Clean and minimal always.** Whatever the direction: remove everything that doesn't earn its place. One clear focus per screen, generous whitespace, calm hierarchy. Minimal is a quality standard, not a style lock.
- **Simple to use.** If a first-time user needs instructions, redesign. Familiar patterns, one obvious primary action, no mystery icons.
- **Complete, never half-done.** Every screen ships with loading, empty, error and success states. Edge cases are designed, not discovered by users.
- **Consistency inside the product.** One design language per app: same components, spacing rhythm, icon family, corner character and motion character everywhere.
- **Real icons only** — one family per product (§9). Emoji belong in user content, never in UI chrome.
- **Both themes designed** when the product supports light + dark — each deliberately, never a blind inversion.
- **NEVER Material 3's look.** No stock Material components, no Material color-role soup, no corner-FAB clichés, no ripple/elevation language. Android UI here is 100% custom-designed (Compose is only the toolkit).
- **Performance is part of design.** An animation that drops frames is a design bug. Everything in §7 (motion) and §8 (performance) is mandatory, not optional.

## 2. The reference feel (a starting point, not a cage)

The calm baseline the owner loves — use it as the default *feel*, then adapt freely:

- **Surfaces:** clean neutrals — pure white, soft light gray, true black or deep charcoal. (Warm/cream tints are allowed if a product wants them, but they are NOT the default and never required.)
- **Structure:** content in grouped cards on a quiet background; one hero surface may invert (dark card on light bg, or light card on dark bg) with big quiet numbers for the key figure.
- **Navigation:** a **floating pill bottom bar** — inset 16–20 from the edges, full-pill radius, soft shadow; icon+label items; the active item is a filled pill (dark or accent); an optional round center action button, slightly raised.
- **Type:** big, quiet, confident numbers and titles; small calm captions; nothing shouts.
- **Accents:** tiny and soft — a small dot, a caption, one filled pill — never a flood of color.
- **Icons:** thin outline style, consistent stroke.

## 3. Colors — total freedom, one method

There is NO house palette and NO mandatory scheme. Build each product's palette like this:

1. **Start from the product's world** — content, brand, audience, mood. Let them nominate the hue family.
2. **Structure every palette the same way:** a neutral ramp (background → surface → raised → border → text-secondary → text-primary) + **one primary accent** + at most one supporting accent + semantic colors (success / warning / danger / info) used ONLY for meaning.
3. **The monochrome option (strong, often the best):** white / black / full gray ramp + exactly ONE accent color (e.g. one blue, one green, one orange). Maximum cleanliness, zero color fights, timeless. Use it whenever the product doesn't need expressive color — tools, finance, productivity, content readers.
4. **The expressive option:** when content is colorful (media, kids, games, social), let content carry the color (posters, covers, photos) while the chrome stays neutral — or build a real brand palette with 2–3 harmonized hues. Still disciplined: most pixels stay neutral.
5. **Build ramps, not random shades:** each color needs its steps (bg tint, soft bg for chips = accent at 8–12% alpha, border, text-on-accent). In dark themes, higher surfaces get lighter; in light themes, cards get whiter or one step deeper.
6. **Contrast is law:** body text ≥ 4.5:1, large text ≥ 3:1, in BOTH themes. Check with Radix Colors / Open Color scales or any contrast checker before shipping.
7. **Accent discipline:** the accent marks primary actions, the active state and key highlights — if everything is accent, nothing is.

Palette recipes (examples to start from — all adjustable, none mandatory):
- **Mono + blue:** neutrals `#FFFFFF #F7F7F8 #EDEDEF #17181A #6E7076`, accent `#2563EB`
- **Mono + green:** same neutrals, accent `#0E9F6E`
- **Dark mono:** bg `#0A0A0B`, surface `#161618`, raised `#202023`, border `rgba(255,255,255,.08)`, text `#F5F5F4` / `#A1A1AA`, accent = product's pick
- **Brand expressive:** derive from the product logo — primary hue + one analogous support hue + full neutral ramp

## 4. Foundations in detail

### Spacing
- Base unit 4; all spacing from `4, 8, 12, 16, 20, 24, 32, 40, 48, 64`.
- Screen padding: 16 (compact) / 20–24 (large). Card internal padding: 16 (20 for hero cards). Gap between grouped cards: 12–16. Gap between unrelated sections: 24–32. Icon-to-label gap: 6–8. Label-to-field gap: 6–8.
- Proximity is meaning: things 8 apart are related; things 24+ apart are not. Never let spacing be accidental.

### Typography
- One family per product (two max: display + text). Latin: Inter (default), or a character font when personality demands. Persian: **Vazirmatn** (§11).
- Scale (sp): Display 30/700 · H1 24/700 · H2 20/600 · Title 17/600 · Body 15.5–16/400 · Body-sm 14/400 · Caption 13/400–500 · Micro 11.5–12/500. Line-height: body 1.55, titles 1.25, captions 1.4. Letter-spacing: 0 for body, −0.01em for big titles, +0.02em for all-caps micro labels.
- Numbers for money/stats: tabular figures where the font supports them; big figures get Display or H1 at 600–700, never bold-everything.

### Corners (restrained — hard rule)
- **Normal radius: 8–12** — cards 12, buttons 10–12, inputs 10–12, images 8–12, small chips 8.
- **Big rounding is reserved for important pieces only:** floating pill bar (full pill), bottom sheets (20–24 top), hero surfaces (16–20), avatars (full circle), pills/tags (full).
- Nothing else gets bubbly. One corner character per product, applied consistently (nested corners: inner radius = outer − padding, min 4).

### Depth
Pick ONE language per product: (a) flat + 1px borders, (b) soft shadows (single layer, `0 4px 16px rgba(0,0,0,.06)` light / none in dark), (c) tonal layering (surface steps, no shadows). Floating elements (pill bar, sheets, menus) may always use a soft shadow. Never stack multiple shadows; never shadow ordinary cards in language (a) or (c).

### Layout
- Mobile-first, one focus column for flows; max content width 1120–1200 on web/desktop.
- Lists for content, 2-col grids for visual media only. Safe areas always. Touch targets ≥ 48×48dp, ≥ 8dp apart.
- Sticky elements: top bar and/or pill bottom bar only.
- Headers: screen title left (RTL: right), one trailing action max two. Collapsing large-title headers for content apps.

### Linework — pixel-precise lines (خط‌کشی دقیق — hard rule)
Every line in the UI — borders, dividers, strokes, outlines, chart lines — is drawn with intent and lands exactly on the pixel grid. Sloppy lines are the fastest way to look amateur.

- **Hairlines are true hairlines:** dividers and card borders are **1 physical pixel** (in Compose: `0.5.dp`–`1.dp` chosen so it rasterizes to exactly 1px on the target density — use `DividerDefaults`/a `Hairline` token defined as `1.dp / density` where precision matters; on web: `1px` with `transform: scaleY(.5)`-style retina hairlines only when the design calls for them).
- **One stroke weight per role, everywhere:** border weight (usually 1px), input outline (1px idle / 1.5–2px focus), icon stroke (1.5–2px at 24px, §9), chart/grid lines (1px, border color at reduced alpha). Never mix 1px and 2px borders on sibling elements.
- **Alignment:** dividers inset exactly to the text start of their row (e.g. 16 or 68dp when an avatar/icon leads) — the same inset for every row in a list. Borders align to the spacing grid; a line never starts or ends at a random x.
- **No double lines:** never stack a border AND a shadow AND a tonal step on the same edge — pick one separator language per product (§4 depth) and keep it pure.
- **Crisp at every density:** lines snap to whole physical pixels (avoid fractional dp offsets that smear into gray blur); test at mdpi and xxxhdpi — a line that looks gray-fuzzy on either is wrong.
- **Color discipline:** lines use the border token (light: black at 6–8% alpha or the ramp's border step; dark: white at 8–10% alpha). Never pure black lines on white, never random gray hexes per component.
- **Geometry lines count too:** progress tracks, sliders, chart axes, table rules, dashed connectors — same weights, same token, rounded caps where the product's corner character is soft.
- **Focus/selected outlines** are the only lines allowed to be accent-colored and thicker (1.5–2px) — that's how users read them as \"active\".

## 5. ANDROID — the priority platform

Native **Kotlin + Jetpack Compose** as the toolkit, **fully custom design** on top. Material 3's visual language is banned: no stock Material component looks (`NavigationBar`, `Card`, `Button`, `FAB`, `TopAppBar`…), no Material color roles as the design, no ripple/elevation language. Compose primitives (`Box`, `Column`, `Row`, `LazyColumn`, `Canvas`, gestures, animation APIs) + your own components only. A bare theme holder for tokens is fine plumbing — the pixels must never look like Material. (Java/Views projects: same design via custom drawables/styles; every rule here is stack-agnostic.)

- **Custom theme first:** `AppColors` (light+dark objects), `AppTypography`, `AppShapes` as plain Kotlin objects / CompositionLocals — defined once, used everywhere. Zero ad-hoc hex/dp in screens.
- **Component kit before screens:** build the product's buttons, inputs, cards, chips, pill bar, sheets, dialogs, skeletons as reusable composables with all states (default/pressed/disabled/loading/error) — then screens are assembly, not invention.
- **Edge-to-edge:** `enableEdgeToEdge()`, insets via `WindowInsets.safeDrawing`, status/nav icon contrast per theme.
- **Navigation:** custom floating pill bar (3–5 destinations, icon+label, filled-pill active state, optional raised center button) on phones; matching custom rail / list-detail on tablets & foldables (window size classes). Predictive back enabled (`android:enableOnBackInvokedCallback`) and respected.
- **System surfaces:** adaptive icon (fg/bg layers + monochrome themed variant), splash via SplashScreen API in product style, Glance widgets styled to match, app shortcuts for power actions.
- **Details:** `contentDescription` on every actionable icon; font scaling to 1.3× without breakage; RTL mirroring; haptics on key actions (confirm on success, light impact on primary taps — never on scroll); scroll behavior smooth with over-scroll tint matched to theme.
- **Images:** Coil with exact-size requests, crossfade 200ms, surface-color placeholders, memory+disk cache default. Posters/covers get the product's image radius (8–12) and a fixed aspect ratio — no layout shift ever.

## 5B. WEB — the same language, web-native execution

The web is NOT a separate skill and NOT a different look: same design language (§1–§4: same tokens, same color method, same corner discipline, same precise linework, same pill-nav idea adapted as a floating dock/header pill, same grouped cards), executed with web-native technology at extreme speed. A user who knows the Android app must recognize the web app instantly — and vice versa.

### Stack & architecture
- **Tokens in CSS custom properties** (`--bg, --surface, --border, --text, --accent, --r-card…`) generated from the same source as the Android theme — one design system, two renderers. Dark theme via `prefers-color-scheme` + a manual toggle that sets `data-theme`.
- **Framework by need, performance always:** static/content → SSG (Astro/Next static) with islands of interactivity; app-like → React/Vue/Svelte with SSR/ISR where SEO or first paint matters; never ship a heavy SPA for a page that could be static HTML.
- **Modern CSS first:** container queries, `:has()`, cascade layers, logical properties (RTL for free), `color-mix()` for tints, nesting — reach for JS only when CSS genuinely can't.
- **Semantic HTML + landmarks** (`header/nav/main/footer`, one `h1`, real buttons/links) — accessibility and SEO are structure, not afterthoughts.

### Web performance law (hard targets, measured on Moto G-class + throttled 4G)
- **Core Web Vitals:** LCP ≤ 1.8s (never above 2.5s), INP ≤ 200ms, CLS ≤ 0.05 (never above 0.1). Zero layout shift: every image/embed has width/height or aspect-ratio reserved.
- **Budgets:** initial JS ≤ 150KB gzip for content sites (≤ 200KB for real apps), CSS ≤ 50KB gzip, hero image ≤ 150KB. Code-split by route; lazy-load everything below the fold and every heavy widget (maps, charts, editors) on interaction or intersection.
- **Images:** AVIF/WebP with `srcset`/`sizes`, `fetchpriority="high"` ONLY on the LCP image, `loading="lazy"` + `decoding="async"` on the rest. No image ships larger than its display box ×2.
- **Fonts:** subset + `font-display: swap` (or optional), preload only the primary weight, system-font fallback metrics matched (`size-adjust`) so swap doesn't shift layout.
- **Rendering:** critical CSS inlined or first-loaded; no render-blocking third parties; analytics/tags deferred and consent-gated; preconnect to real origins only.
- **Interaction:** handlers passive and tiny; expensive work in rAF or off the main thread; long tasks split (< 50ms chunks); virtualized long lists.
- **Caching:** immutable hashed assets with long cache headers, HTML revalidated; service worker only when offline/PWA behavior is a product feature — not by default.

### The web's famous animations — clean edition
Use the celebrated web motion toolkit, kept inside the §7 jelly discipline (springs, transform/opacity only, exits faster, reduced-motion respected):

| Technique | Use it for | Notes |
|---|---|---|
| **View Transitions API** (`document.startViewTransition`, CSS `view-transition-name`) | page-to-page and state morphs — THE modern web signature move | shared elements (card → detail hero) with matching names; fallback = fade |
| **Scroll-driven animations** (`animation-timeline: scroll()` / `view()`) | reveal-on-scroll, parallax-lite, progress bars, header shrink | pure CSS, zero JS cost; keep amplitudes small and clean |
| **Motion (Framer Motion)** springs + `layout` / `layoutId` | React apps: layout animation, shared-element, gesture (drag/swipe) | same stiffness/damping numbers as the §7 table |
| **GSAP + ScrollTrigger** | marketing/landing pages: pinned scenes, sequenced storytelling, SVG line-draw | one timeline per scene; kill triggers on unmount; never on app-like UIs where springs suffice |
| **Lenis** smooth scrolling | landing pages & portfolios that want buttery scroll | disable on app UIs and for reduced-motion; never hijack native scroll in tools |
| **FLIP technique** (via Motion/GSAP Flip or hand-rolled) | list reordering, filtering, grid↔list morphs | measure–invert–play; transform only |
| **Reveal systems** (IntersectionObserver + CSS classes) | fade-up stagger for sections/cards (24ms stagger, max ~8) | the classic clean SaaS entrance; once-only, subtle (12–16px rise) |
| **Micro-interactions** | magnetic hover (desktop, subtle), button shine/press, animated counters, skeleton shimmer, success checks (Lottie) | one delight per view, maximum |
| **Text effects** | word/line split reveal on hero headlines (SplitText/manual spans), gradient-free type masks | headlines only; body text never animates |

Banned on the web too: janky parallax (non-transform), autoplay carousels, cursor trails, preloader screens that block content, scroll-jacking in apps, animating `width/height/top/left`.

### Web components parity
Same spec as §6 with web states added: hover (tint/shift 120ms), `:focus-visible` ring (2px accent at 2px offset — keyboard users always see focus), active press (scale .98). Header: slim, sticky, blur-free (solid surface + hairline border) or the floating pill dock for app-like products. Tables: hairline row rules (§4 linework), sticky header row, zebra never (use spacing/hover). Forms: identical label/helper/error pattern as Android.

### Web checklist (adds to §14)
- [ ] Same tokens/language as the Android app — side-by-side they are obviously one product
- [ ] CWV measured (lab + field mindset): LCP ≤ 1.8s, INP ≤ 200ms, CLS ≤ 0.05 on throttled mid-range
- [ ] Budgets respected: JS/CSS/image weights; route-level code splitting; lazy below-fold
- [ ] Animations from the famous-clean table only; transform/opacity; reduced-motion path works
- [ ] Keyboard: full navigation, visible focus, logical tab order; semantic landmarks; RTL via logical properties

## 6. Components — pro spec

- **Primary button:** accent bg, on-accent text, height 50 (48 min), radius 10–12, text 15.5/600, horizontal padding 20. Pressed: scale 0.98 or 6% darker. Loading: spinner replaces label, width unchanged. Disabled: 40% alpha, no shadow.
- **Secondary button:** surface bg + 1px border, primary text. **Ghost:** text + optional icon, no bg.
- **Icon buttons:** 40–44dp visual, 48dp touch, icon 22–24.
- **Inputs:** height 50–54, radius 10–12, bg surface or white, 1px border; label above (13/500, secondary), helper/error below (12.5). Focus: accent border 1.5px. Error: danger border + message; success: subtle check icon. Password visibility toggle; correct keyboard types & autofill hints always.
- **Cards:** padding 16, radius 12, border or tonal step per depth language. Clickable cards: pressed scale 0.99 + tint. The signature content card is designed FIRST; all other cards inherit its language.
- **Chips/tags:** height 32–36, radius 8 or pill (if the product chose pills), 13.5/500; selected = accent soft bg + accent text or filled accent.
- **Tabs/segmented:** segmented control on a surface track, selected segment raised/filled, spring slide between segments (§7).
- **Bottom sheet:** radius 20–24 top, drag handle (36×4, border color), scrim `rgba(0,0,0,.4)`, spring open (§7), swipe-down dismiss.
- **Dialogs:** radius 16–20 (important piece), padding 20–24, title 17/600, actions right-aligned (RTL: left), one primary + one ghost.
- **Menus/popovers:** radius 12, item height 44–48, icon 20 + label 14.5, soft shadow, scale-in from anchor (0.95→1, 150ms).
- **Toast/snackbar:** bottom, above pill bar, dark surface (or inverted), radius 10, one line + optional action, 3–4s.
- **Progress:** determinate bars radius full, height 4–6, accent fill on surface track; indeterminate = shimmer skeleton or smooth spinner (never the stock Material one in custom UI — draw a simple arc spinner in accent).
- **Skeletons:** exact silhouettes of real content in surface color, gentle pulse 1200ms or a slow shimmer; content crossfades in (150–200ms) with zero layout shift.
- **Empty state:** one icon (48, secondary), one line of text, one action button. **Error state:** what happened in human words + retry button. **Offline:** slim banner or empty-state variant.
- **Badges:** 11/600, pill, semantic soft bg (color at 10–12% alpha + full-color text).
- **Avatars:** circle; image, or initials on accent-soft bg; sizes 32/40/48/64.
- **Dividers:** 1px border color, inset to content start in lists; or spacing instead — prefer spacing.

## 7. Motion — jelly-smooth, spring-first (mandatory system)

Motion character: **jelly** — soft springs with a whisper of overshoot on playful elements, clean critically-damped springs on serious ones. Motion explains change; it never decorates. If an animation can't hold full frame rate, simplify it until it can (§8).

### The spring table (Compose `spring()`)
| Use | dampingRatio | stiffness | Feel |
|---|---|---|---|
| Press feedback (scale) | 0.55 | 900 | instant jelly tap |
| Segmented / tab indicator slide | 0.72 | 480 | smooth glide, tiny settle |
| Bottom sheet open | 0.78 | 380 | soft landing |
| Sheet/dialog dismiss | no spring — tween 180ms out | — | exits are fast |
| Card/list item entrance | 0.85 | 350 | calm rise |
| Toggle/switch | 0.62 | 700 | playful snap |
| Drag-release snap-back | 0.65 | 500 | rubber, controlled |
| Hero number count / progress | tween 600–900ms, FastOutSlowIn | — | numbers don't bounce |

Rules: overshoot only where playful (press, toggle, snap-back); never on text, numbers, or page transitions. Page/screen transitions: shared-element where identities match, else fade + 12px slide, 250–320ms. List entrances: stagger 24ms/item, max 8 items, `animateItem` / item placement springs on reorder. Pull states, swipe-to-dismiss and draggable elements follow the finger 1:1 and release into the snap-back spring.

### Web / other stacks
Same numbers: springs via Motion/Framer Motion (`type:\"spring\", stiffness, damping` ≈ table), GSAP `elastic.out` only for playful accents at low amplitude; Lottie for crafted moments (success check, empty state, onboarding) at ≤ 500KB JSON, dotLottie preferred; Rive for stateful interactive animation.

### Motion hygiene
- Animate ONLY transform (scale/translate/rotation) and alpha — GPU-cheap. NEVER animate layout dimensions, padding, or text size in a loop.
- Every animation cancellable and interruptible (springs are, by nature).
- Respect reduced-motion: replace springs/slides with 120ms fades.
- Haptics sync with motion landings on key actions only.

## 8. Performance — NEVER jank, NEVER hang (mandatory engineering)

The UI must hold the display's full rate (60/90/120Hz) during scroll, animation and transitions. Budget: **≤ 8ms of work per frame** at 120Hz (16ms at 60Hz) on a mid-range device.

### Compose performance law
- **Recomposition discipline:** stable parameters (immutable data classes, `@Immutable` where apt); never pass lambdas that capture changing state into heavy children — pass values or method references; `remember` every computed object; `derivedStateOf` for values derived from scroll/state that change often.
- **Defer state reads:** read scroll/offset state as late as possible — in `graphicsLayer { }`, `offset { IntOffset(...) }` lambdas and draw scopes, NOT in composition. Animating via `Modifier.graphicsLayer` (translation/scale/alpha) never triggers recomposition or relayout.
- **Lists:** `LazyColumn/LazyRow` with stable `key`s and `contentType`; items lightweight; images pre-sized; no heavy work inside item composables; `animateItem` for placement changes.
- **No work on the main thread:** decoding, JSON, DB, network off-main (Dispatchers.IO/Default); UI thread only draws. Long lists prefetch via Coil and pagination.
- **Draw efficiency:** `Canvas`/`drawBehind` for custom graphics instead of nested boxes; clip with `graphicsLayer`/shapes, avoid `shadow` on huge areas (shadows are expensive — the pill bar's soft shadow is the budget exception, keep blur radius modest).
- **Release builds are the truth:** test performance ONLY in release + R8/minify; use Baseline Profiles (generate and ship) for startup and key journeys; Macrobenchmark for scroll/animation verification on real journeys.
- **Startup:** cold start budget < 1.5s to first meaningful frame on mid-range hardware: lazy-init SDKs, no blocking work in `Application.onCreate`, splash exits on first frame readiness.
- **Memory:** bitmaps sized to their display box (Coil `size()`), no full-res decodes for thumbnails; watch for leaks in long sessions.
- **Web:** the full web performance law lives in §5B (CWV targets, budgets, splitting) — it is mandatory there, not a summary.

### Lightweight & smooth on EVERY device (hard rule)
The app must feel premium on a flagship AND on a 2–3GB-RAM budget phone. Design and budget for the weakest device, then let strong devices enjoy the headroom.

- **Size discipline:** vectors over rasters everywhere; WebP/AVIF for photos, sized to display; fonts subset to the weights actually used (max 3–4); no heavy libraries for one small feature; R8 + resource shrinking ON; app bundles (AAB) with density/language splits. Target: the download should feel instant on a slow connection — every MB must justify itself.
- **Adaptive quality:** detect the device's tier (refresh rate, RAM, GPU class via `ActivityManager`/display mode) and scale the expensive garnish: full springs + soft shadows + blur on strong devices; simpler fades, no blur, reduced shadow on weak ones. The LAYOUT and design never change — only the cost of the decoration.
- **Overdraw ≤ 2×** on content screens: no stacked opaque backgrounds (window bg + screen bg + card bg all painting the same pixels); backgrounds transparent where the parent already paints.
- **Blur is a luxury, not a tool:** real-time blur (RenderEffect) only on small, static-ish areas and only on capable devices; everywhere else fake it with pre-tinted surfaces.
- **Battery & thermals:** no perpetual animations off-screen (pause when not visible / when app backgrounded); OLED-friendly dark theme (true-black backgrounds where the design allows); animations stop at rest — a spring that never sleeps is a bug.
- **Network frugality:** cache aggressively (images, API responses with TTLs), paginate, compress payloads (gzip), prefetch only what's likely next; the app stays usable on 3G and offline for already-seen content.
- **Memory ceiling:** keep the steady-state footprint lean — image caches capped, no leaked contexts/composables, large data streamed/paged from DB (Room/Paging) instead of held in RAM.
- **Verify on the weakest target:** the release build is tested on a low-end profile (2–3GB RAM, 60Hz, slower CPU — a real device or a throttled emulator) for the main journeys: cold start, main scroll, heaviest animation. If it isn't smooth THERE, it isn't done.

### Jank triage (when something stutters)
1. Reproduce in release build on a real mid-range device (never trust the emulator or debug build).
2. Find the frame drops (Android Studio Profiler / Perfetto / Macrobenchmark frame timing).
3. Usual suspects in order: state read too high in the tree → move it down/defer it; unstable params recomposing the world → stabilize; image too big → size it; layout animation → graphicsLayer; main-thread IO → move it off.
4. Re-measure. \"Feels smooth\" is not a measurement.

## 9. Icons — rules + best sources

One family per product; consistent stroke (1.5–2px outline at 24px) or consistent fill — never mixed. Sizes: 20 inline, 22–24 toolbars/nav, 28–32 feature spots. Color always inherited from theme tokens. Icon + label in navigation. Directional icons mirror in RTL.

| Site | What |
|---|---|
| [Iconify](https://iconify.design) | 200k+ icons, all families below, one API/CDN: `api.iconify.design/{set}/{name}.svg` |
| [Lucide](https://lucide.dev) | clean modern default (web + converted vectors for Android) |
| [Phosphor](https://phosphoricons.com) | six weights — thin to fill, very flexible |
| [Heroicons](https://heroicons.com) | clean outline/solid pairs |
| [Tabler Icons](https://tabler.io/icons) | 5,000+ crisp stroke icons, MIT |
| [Material Symbols](https://fonts.google.com/icons) | Google's icon set — use as ICONS only (the Material design language itself is banned) |
| [Simple Icons](https://simpleicons.org) | brand logos as SVG |
| [Remix Icon](https://remixicon.com) | systematic, great for dashboards |
| [SVG Repo](https://www.svgrepo.com) | huge mixed library — check license per icon |
| [Font Awesome Free](https://fontawesome.com) | classic, widely recognized |

Android: ship icons as vector drawables or a tiny custom `Icon` composable drawing from path data, tinted by theme. Animated icon sets when motion is needed: Iconify `svg-spinners`, `line-md`.

## 10. Illustrations, images & assets

- Illustrations (one style per product, recolored to the product palette): [unDraw](https://undraw.co), [Storyset](https://storyset.com), [Open Peeps](https://www.openpeeps.com), [Humaaans](https://www.humaaans.com), [DrawKit](https://www.drawkit.com), [Blush](https://blush.design).
- Photos via API (licenses stay clean): [Openverse](https://openverse.org) (CC), Pexels / Unsplash / Pixabay.
- Avatars: DiceBear API (`api.dicebear.com/9.x/{style}/svg?seed=…`) or initials per §6.
- Crafted animation assets: LottieFiles (free tier), Rive community files.
- Placeholders during development only (picsum.photos, placehold.co) — never shipped.

## 11. Persian / RTL

- Full RTL: layout mirrors; directional icons (back, send, arrows) mirror, symmetric ones don't. Compose: `LocalLayoutDirection = LayoutDirection.Rtl`; web: `dir=\"rtl\"`.
- Font: **Vazirmatn** (400/500/700 usually enough). Latin words/numbers inside Persian text keep the same font for a unified look.
- Digits: pick ONE policy per product (Persian digits for fa content; Latin for codes, prices in technical contexts) and apply it everywhere.
- Dates: Jalali (شمسی) via a real Jalali library — never hand-rolled conversion.
- Persian text runs ~15% longer than English: flexible containers, no fixed-width text boxes, test longest realistic strings.
- Bidi isolation (`dir=\"auto\"`, unicode isolates) for usernames, URLs, codes inside Persian sentences.

## 12. Accessibility minimums

Contrast ≥ 4.5:1 body / ≥ 3:1 large text, both themes • touch targets ≥ 48dp with ≥ 8dp separation • visible pressed/focus states • contentDescription / aria-label on every icon-only action • state never by color alone • survives 1.3× font scale • reduced-motion respected (§7).

## 13. Workflow

1. **Understand the product** — audience, content, the one primary action per screen, the feeling it should give.
2. **Choose the direction freely** — palette by §3 (monochrome+accent is a first-class option), corner character (§4), depth language, icon family, motion character (§7). Write them down as the product's mini design system BEFORE screens.
3. **Android first:** theme tokens → component kit (§6, all states) → signature content card → screens → adaptive layouts → icon/splash/widgets.
4. **States pass:** loading skeletons, empty, error, offline, success — for every screen.
5. **Motion pass:** apply the spring table; verify each animation at full frame rate on a mid-range device (release build).
6. **Performance pass (§8)** and dark-theme + RTL passes.
7. **Self-review (§14).** Compare with the best app in the category; if ours wouldn't sit proudly beside it, keep polishing.

## 14. Pre-delivery checklist

- [ ] The look fits THIS product — palette chosen by the method, disciplined, contrast passing, both themes designed
- [ ] Zero Material 3 look anywhere; 100% custom design system
- [ ] Clean & minimal: nothing on screen without a job; one focus per screen; spacing rhythm consistent
- [ ] Corners: 8–12 normal; big rounding ONLY on pill bar / sheets / hero / avatars / pills
- [ ] Floating pill bottom bar (if bottom nav) with filled active pill; touch targets ≥ 48dp
- [ ] Components: every state designed (pressed/disabled/loading/error); inputs labeled; signature card first
- [ ] Complete: loading (skeleton) / empty / error / success / offline for every screen
- [ ] Motion: spring table applied, jelly where playful, transform/alpha only, interruptible, reduced-motion fallback
- [ ] Linework: hairlines are true 1px, one stroke weight per role, dividers inset-aligned, no border+shadow doubles, crisp at mdpi and xxxhdpi
- [ ] Performance: release-build scroll + animation at full refresh rate on a mid-range device; deferred state reads; stable keys; sized images; Baseline Profile shipped — **no jank, no hangs, no exceptions**
- [ ] Lightweight & universal: small install size (vectors, subset fonts, R8/shrinking), adaptive quality per device tier, overdraw ≤ 2×, smooth on the weakest target device (2–3GB RAM) — verified, not assumed
- [ ] One icon family; one font family; haptics only on key actions
- [ ] (fa) Vazirmatn, RTL mirroring, Jalali, digit policy
- [ ] Final test: open the best competitor — does ours belong next to it?
"
---
*AmPa Studio — the best UI for every product. Clean. Minimal. Simple. Jelly-smooth. Awesome.*
*v2 — unrestricted colors, monochrome-friendly, spring-motion system, zero-jank engineering.*
