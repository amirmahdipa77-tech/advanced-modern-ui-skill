---
name: advanced-modern-web-ui
description: >-
  Design and build the BEST website / web-app UI — clean, minimal, simple, complete, with total creative freedom. Web ONLY, fully self-contained (native Android has its own separate skill: advanced-modern-ui). Colors FREE (monochrome + one accent is a first-class option, never mandatory); the web's famous clean animations (View Transitions, scroll-driven, Motion springs, GSAP, Lenis, FLIP) kept jelly-smooth; pixel-precise 1px linework; Core Web Vitals targets and weight budgets — ultra-fast, ultra-light, smooth on every device.
---

# Advanced Modern Web UI — Web Skill (condensed)

Mission: the best UI this site can have. Clean, minimal, simple, complete, modern — at the level of Linear, Stripe, Vercel, Apple on the web. Precise guidance, zero fluff.

## 0. Defaults, not laws — read this first
This skill is a design language with a strong point of view, NOT a law book. Almost everything here is a **strong default**: the choice to make when nothing argues against it. **The product always wins** — when a default fights this product's subject, audience, content or platform feel, break it deliberately and say in one line why. Only a short core is non-negotiable: (1) clean & minimal, (2) fast & smooth — the performance sections, because physics doesn't negotiate, (3) complete states (loading / empty / error / success), (4) whatever the user explicitly asked for. Everything else — colors, corners, bars, motion numbers — is guidance with conviction, not compulsion. Judgment is the skill; these pages are its starting point.

## 1. Principles
- **Best fit wins:** the look follows the product, audience, content — never a template.
- **Original per product (strong default):** every site's design is derived from ITS subject, content and audience — old, generic, copy-paste design is avoided. Each product earns at least one signature structure/element that belongs to it alone. Same design language ≠ same design: if another product's content could be swapped in and the design wouldn't notice, start over. This applies EVERYWHERE — every page, section and component; no recycled corner anywhere in the product.
- **Clean & minimal:** nothing on screen without a job; one focus per view; generous whitespace; calm hierarchy.
- **Simple:** first-time visitors succeed without thinking; one obvious primary action per view.
- **Complete:** every view ships loading / empty / error / success states; every form validates kindly.
- **Consistent:** one design language per site — tokens, components, corners, icons, motion.
- **Real icons only** (from SVGIconify, §7); emoji in user content, never in UI chrome.
- **A touch of mobile (strong default):** web design borrows a LITTLE mobile-app feel — app-like cards and sheets, comfortable touch targets, an optional bottom dock on app-like products, gesture-friendly media. Season lightly: it should still feel like the web, just warmer and more tactile — never a phone UI stretched across a desktop.
- **Performance is design:** a slow or janky page is a design bug (§5 — the performance core).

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

### Site icon — when the product has no icon yet
- **The user provided one → use theirs, exactly, always.** No redrawing, no "improving".
- **No icon and you can generate images →** generate a bespoke icon/logo mark for THIS product: clean, minimal, one clear glyph/metaphor from the product's subject, the product's accent, no text, no clutter, legible at 16px favicon size.
- **No icon and no image generation →** build it with code: a clean inline SVG mark (paths/shapes), same rules — one glyph, minimal, product-true.
- Never ship a default framework favicon, a stock glyph, or a letter-in-a-box placeholder as the final icon.

## 2. The reference feel (baseline, adaptable)
Clean neutral backgrounds — white / light gray / black / deep charcoal. **Backgrounds are never cream.** Content in grouped cards on a quiet background; one hero may invert (dark on light or light on dark) with the key message/figure big and quiet. Navigation: slim sticky header (solid surface + hairline); bottom navigation is a **docked bar** by default — floating **glass** only for online/social web apps (§6). Thin outline icons. Accents tiny and soft — never a color flood.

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
1. The product's world nominates the hue family.
2. Structure: neutral ramp (bg → surface → raised → border → text-2 → text-1) + ONE primary accent (+ ≤1 support) + semantics for meaning only.
3. **Not all monochrome (strong default):** a fully monochrome site is NOT a finished design, and monochrome is never the style — it is only the stage. Neutrals hold the chrome; COLOR does the talking: a real accent used meaningfully, plus supporting hues wherever content calls for them, present on every page — not sprinkled on one. Clean and controlled, never a color flood.
4. **Avoid:** purple/violet as an accent or UI color — it cheapens this design language. **Cream backgrounds** — avoided; a Claude-cream tint may appear only as a small surface/accent detail, never as the page background. **Neon / eye-burning colors** — banned everywhere, accents included; color is clean and clear (rule 10), never fluorescent.
5. **Approved color pool (pick per product — dozens of clean hues):** bold red · Telegram blue (#2AABEE family) · moss/swamp green · Claude cream (surfaces only) · plus the wider clean pool — teals, cyans, ambers, oranges, pinks, limes, warm grays — always ramped (rule 6) and contrast-checked. The product's world picks from the pool; taste decides, the pool keeps it clean.
6. Ramps, not random shades: accent needs solid / soft (8–12% tint) / border / on-accent steps. Dark theme designed, not inverted: higher surfaces lighter.
7. Contrast law: body ≥ 4.5:1, large ≥ 3:1, both themes, verified (Radix Colors / Open Color scales help).
8. Tokens in **CSS custom properties** (`--bg, --surface, --raised, --border, --text-1, --text-2, --accent, --accent-soft, --danger…`), theme via `data-theme` + `prefers-color-scheme` default. Never scatter hex in components.
9. **Theme purity (strong default):** a light theme STAYS light — dark colors appear only as text and tiny accents; no big dark blocks or repeated dark surfaces (a single deliberate hero inversion is the only exception). A dark theme STAYS dark — light colors only as text and tiny accents, no big light blocks. Each theme's own family owns ~90% of the pixels.
10. **No matte colors (strong default):** matte, dusty, desaturated color schemes are avoided. Hues stay CLEAN and CLEAR — alive and true, with saturation kept honest; a "soft" accent means an alpha tint of that same clear hue, never a grayed-out version of it. Muted tones exist only where meaning demands (disabled states, secondary text — from the neutral ramp, not chromatic gray). Clean, awesome, minimal: clarity of color, smallness of footprint.
11. **Few colors, never childish (strong default):** the chrome palette is neutrals + ONE accent + semantics — that is all. Screens splashed with many unrelated hues, rainbow categories or playful multicolor chrome are avoided outright; color variety lives inside CONTENT (photos, covers, avatars), never in the UI's own paint. Restrained, tasteful color is the look.

## 4. Foundations
- **Spacing:** base 4; values from 4/8/12/16/20/24/32/40/48/64/96. Page padding 20 (mobile) → 32+ (desktop); content max-width 1120–1200 (reading 680–760); section gaps 48–96 on landing, 24–32 in apps. Proximity = meaning.
- **Size calibration (strong default):** content and components run **2% smaller than ordinary, standard sites — everything × 0.98**: component heights, type sizes, paddings, icon sizes, radii. Nothing oversized or chunky anywhere; the tightening is uniform, so the size ladder and its relationships (§4 alignment) stay exact — the UI simply reads finer and more refined than stock. Exception: click/tap targets keep their accessible minimum (≥ 44px) via invisible padding — visual size shrinks, target size doesn't.
- **Density discipline (strong default):** spacing separates — it never empties. Page padding stays **20** on mobile / 32 on desktop; cards and sections stretch to the container lines, never narrower with hollow margins at the sides; gaps come only from the §4 scale and are never inflated to "fill" a page. A page that looks half-empty with content floating in the middle is a bug: compose the full width, balance the density, let content own the space.
- **Type:** one family. **Font priority when the user names none (Persian products, in this exact order): Rubik → Vazirmatn → Sahel → Samim → Estedad → Shabnam → Plex** — first that fits the feel/weights wins; a user-named font always wins. **The font must suit THIS product** — clean rendering, the right weights for its character; a beautiful font on the wrong product is a wrong font. Latin-only: Inter default; a character font when personality demands. Self-host subset woff2. Fluid scale with `clamp()`: Display 40–56/700 · H1 32–40/700 · H2 24–28/600 · Title 18–20/600 · Body 16/400 (lh 1.6) · Caption 13.5 · Micro 12/500. Letter-spacing −0.02em on display, 0 on body.
- **Corners (strong default):** normal radius **8–12** (cards 12, buttons/inputs 10–12, images 8–12). Big rounding ONLY for important pieces: pill dock/nav (full), modals/sheets (16–20), hero media (16), avatars/pills (full). Nested radius = outer − padding (min 4).
- **Depth:** ONE language — flat + 1px borders, OR single soft shadows, OR tonal steps. Floating elements (dock, menus, modals) may always use one soft shadow.
- **Layout:** CSS Grid/Flex, container queries for components, mobile-first breakpoints (~640 / 900 / 1200). Lists for content, grids for visual media. Sticky = header/dock only.

### Alignment & sizes — one exact system (strong default)
- **Everything aligns:** all elements sit on the 4px grid and share the page's alignment lines — one left/right edge per column, card edges flush, baselines consistent across siblings. Nothing floats off-grid; a misaligned edge is a bug, not a style.
- **Size relationships are a ladder, not guesses:** component heights from one ladder (32/40/48/56/64), icon size paired to its text (icon ≈ 1.3–1.5× the label size; nav icon 22–24 with 13–14 label), avatar/badge/pill sizes scale together, radius grows with the element (small 8 → card 12 → modal 16–20). The same relationships hold on every page.
- **Optical over mathematical:** icons/text optically centered (asymmetric glyphs nudged); equal visual weight beats equal pixels.
- **No clashing extras:** one element, one job — never stack multiple add-ons (badge + dot + ribbon + overlay) competing on the same spot, or decoration fighting content. If two extras collide, one is removed. Whitespace separates; overlays are rare and purposeful.
- **Space resilience (strong default):** the layout must NEVER break when space runs short. Icon+text pairs keep a guaranteed gap (≥ 8px) and the text flexes — `min-width: 0` on flex children, never fixed widths on text containers. Every component defines its shortage behaviour in advance: truncate with ellipsis, wrap, or stack — chosen per component, never accidental overflow, overlap or squeezed glyphs. Stress-test with the longest realistic labels, narrow viewports and 200% zoom before calling a view done.

### Linework — pixel-precise (strong default)
- Borders/dividers = **1px** (`border: 1px solid var(--border)`); retina hairlines (`0.5px` where supported) for the finest separators.
- One stroke weight per role: borders 1px · input outline 1px idle / 2px focus-visible · icon stroke 1.5–2px · table rules 1px. Siblings never mix.
- Dividers align to content start; table row rules span consistently; no border+shadow doubles on one edge.
- Line color = border token only; accent thick lines exist only as focus rings (2px accent, 2px offset, `:focus-visible`).

## 5. Web performance (targets — Moto G-class, throttled 4G)
**Extreme speed is the standard** — if a visitor can perceive waiting, it is not done; the targets below are ceilings, not goals.
- **Core Web Vitals:** LCP ≤ 1.8s (never > 2.5s) · INP ≤ 200ms · CLS ≤ 0.05 (never > 0.1). Zero shift: width/height or aspect-ratio on every image/embed; fonts metric-matched.
- **Budgets:** initial JS ≤ 150KB gzip (content) / ≤ 200KB (apps) · CSS ≤ 50KB gzip · hero image ≤ 150KB. Route-level code splitting; lazy-load below-fold and heavy widgets (maps, charts, editors) on intersection/interaction.
- **Architecture by need:** static/content → SSG (Astro, Next static) with islands; app-like → SSR/ISR where first paint or SEO matters; never a heavy SPA for a page that could be static. Semantic HTML + landmarks always.
- **Images:** AVIF/WebP, `srcset`/`sizes`, never larger than display box ×2; `fetchpriority="high"` ONLY on the LCP image; rest `loading="lazy" decoding="async"`.
- **Fonts:** subset, `font-display: swap`, preload primary weight only.
- **Runtime:** animate transform/opacity only; handlers passive/tiny; tasks chunked < 50ms; long lists virtualized; `content-visibility: auto` for long pages. Third parties deferred, consent-gated, never render-blocking. Hashed immutable assets + long cache; service worker only if offline/PWA is a product feature.
- **Verify:** Lighthouse + WebPageTest mindset on throttled mid-range — not on the dev machine's fiber.

## 6. Motion — the web's famous animations, clean edition
Character: **jelly** — spring physics with a whisper of overshoot on playful elements, clean damping elsewhere; the same numbers as any sibling product (press .55/900 · switch .62/700 · indicator slide .72/480 · sheet .78/380 · entrance .85/350 in spring terms; CSS/tween equivalents: micro 120–180ms, transitions 200–320ms, exits ×0.7). Motion explains change; transform/opacity only; everything interruptible; `prefers-reduced-motion` → 120ms fades.

| Technique | Use | Notes |
|---|---|---|
| **View Transitions API** | page/state morphs, shared elements (card → detail) | the modern web signature; `view-transition-name` pairs; fallback = fade |
| **Scroll-driven animations** (CSS `animation-timeline: scroll()/view()`) | reveals, parallax-lite, progress, header shrink | zero JS cost; small amplitudes |
| **Motion (Framer Motion)** | React: springs, `layout`/`layoutId`, gestures | first choice in React apps |
| **GSAP + ScrollTrigger** | landing/marketing: pinned scenes, timelines, SVG draw | landing pages only; clean up triggers |
| **Lenis** | buttery smooth scroll on landing/portfolio | never in app UIs; off for reduced-motion |
| **FLIP** (Motion/GSAP Flip/hand-rolled) | reorder, filter, grid↔list morphs | transform only |
| **Reveal system** (IntersectionObserver + CSS) | fade-up sections/cards, stagger 24ms, max ~8, rise 12–16px | once-only, subtle |
| **Micro-interactions** | hover tints/shifts (120ms), press scale .98, counters, skeleton shimmer, Lottie success | one delight per view |
| **Hero text reveal** | split word/line rise on headlines | headlines only |

Avoid: scroll-jacking in apps, autoplay carousels, cursor trails, blocking preloaders, parallax on width/height/top, animating layout properties.

### Bottom dock / nav — form + jelly (strong defaults)
**Form:** DEFAULT = **docked bottom bar** for app-like products — full-width, solid surface, hairline top border, clean and quiet, never floating. **Floating is the exception — online/social web apps only** (chat, feeds, communities): then the dock should be **glass** — `backdrop-filter` blur + translucent surface + 1px light border, ALWAYS readable over any content (never melts into the page or vanishes over busy backgrounds), blur cost contained to the dock's area only. A center action, if the product truly needs one, sits INSIDE the bar flush with the items — never a protruding blob that breaks the bar; most products have none.
**Motion:** the dock's motion is the product's signature — a dry or linear dock is a failed dock.
- **One sliding pill:** the active indicator is a SINGLE element that springs between items (Motion `layoutId` / FLIP / hand-rolled transform) — never per-item fades or instant swaps. Spring: indicator slide .72/480 (Motion spring or equivalent); pure-CSS fallback = `cubic-bezier(.22,1.4,.36,1)` 320ms on `transform` only.
- **Jelly travel:** mid-flight the pill stretches slightly along the travel direction (`scaleX` 1.06–1.12, or width-overshoot via the spring) and settles with a whisper of overshoot; the arriving icon pops 1 → 1.18 → 1 on the same spring with a 1–2px y-bounce; labels crossfade/slide 6px, never blink.
- **Press:** item scales .92 on the press spring (.55/900) and springs back — the pill follows the press, it doesn't wait for the route change.
- **Dock entrance & hide:** entrance = rise 16px + fade on the entrance spring; in app-like products the dock may hide on scroll-down (translateY +120%, spring out) and spring back on scroll-up — content never jumps (dock is overlay/fixed, space reserved).
- **Law:** transform/opacity only; NEVER animate `left/width/top` on the indicator; every flight interruptible — a tap mid-flight retargets the same spring from its current position/velocity, never restarts; reduced-motion → instant active swap + 120ms fades.

## 7. Components — pro spec (all states: default/hover/focus-visible/active/disabled/loading/error)
- **Primary button:** accent bg, h 48–52, radius 10–12, 15.5/600, padding-x 22; hover = 5% darker/lighter; active = scale .98; one per view. **Secondary:** surface + 1px border. **Ghost:** text only. **Icon button:** 40–44 box, icon 22–24.
- **Input:** h 50–54, radius 10–12, label above (13/500), helper/error below (12.5); focus = accent border + soft ring; error = danger border + message; correct `type`/`autocomplete` always.
- **Card:** padding 16–20, radius 12, separator per depth language; hover (if clickable) = border-accent tint or translateY(−2px) + soft shadow, 150ms. Design the signature card first.
- **Header/nav:** h 56–64, solid surface + hairline bottom; bottom navigation follows the §6 form pattern — docked by default, floating **glass** only for online/social apps, jelly motion as the default. Mobile nav = sheet/menu, never a cramped row.
- **Modal:** radius 16–20, padding 24, scrim black 40%, scale-in .96→1 + fade 180ms; Esc/backdrop dismiss; focus trapped. **Menu/popover:** radius 12, item h 40–44, scale-in from anchor 150ms.
- **Table:** hairline row rules, sticky header, row hover tint, numeric columns right-aligned with tabular figures; on mobile → cards, never horizontal squeeze.
- **Chip/tag:** h 32–36, radius 8 or pill, 13.5/500; selected = accent-soft + accent text or filled.
- **Toast:** bottom (above dock), inverted surface, radius 10, one line + optional action, 3–4s.
- **Skeleton:** exact silhouettes, surface color, pulse 1200ms or slow shimmer; swap with 150–200ms crossfade, zero shift. **Spinners (strong default):** when a spinner is needed, take a clean SVG spinner from SVGIconify's spinner libraries (`svg-spinners` / `line-md`), accent-tinted, sized to context — never a default browser/framework spinner. **Empty:** icon 48 + line + action. **Error:** human words + retry.
- **Badge:** 11–12/600 pill, semantic soft bg. **Avatar:** circle, image or initials on accent-soft; 32/40/48/64.
- **Icons:** **[SVGIconify](https://svgiconify.com) — that source is the default** (343K+ free SVG icons from 240 libraries; export SVG/PNG/JSX/Base64, no account), never simple/old icon sets or stock packs from elsewhere. **No forced library:** use whichever SVGIconify icons fit each need and the product — just keep them CLEAN and visually consistent (similar stroke/style across the site; Solar, Mingcute, Phosphor, Iconamoon, Hugeicons, Lucide are the clean modern libraries to hunt in). Inline the exported SVG (or JSX in frameworks), `currentColor`, sizes 20/24/28–32. Brands: the Simple Icons library, also on SVGIconify. Animated: the `svg-spinners` / `line-md` libraries, also there.
- **Assets:** illustrations one style recolored (unDraw, Storyset, Open Peeps, Humaaans, DrawKit, Blush); photos via API (Openverse, Pexels, Unsplash, Pixabay); avatars DiceBear API or initials; crafted motion from LottieFiles (dotLottie ≤ 500KB), Rive.

## 8. RTL / Persian & accessibility
- RTL via logical properties (`margin-inline-start`, `inset-inline`, `text-align: start`) + `dir="rtl"` — layout mirrors for free; directional icons mirror manually.
- Font per the §4 priority chain; one digit policy per product; Jalali dates via a real library; bidi isolation for usernames/URLs/codes; +15% text expansion — flexible containers.
- A11y: contrast §3; full keyboard navigation with visible `:focus-visible`; landmarks + one h1 + real buttons/links; aria-labels on icon-only actions; state never by color alone; survives 200% zoom / 1.3× text.

## 9. Workflow
1. Know the product: audience, content, one primary action per view, the feeling.
2. Fix the mini design system: palette (§3), corners, depth, icon family, motion character — as CSS tokens before building views.
3. Structure (semantic HTML) → components (§7, all states) → views → responsive passes.
4. States pass → motion pass (§6) → performance pass (§5, measured) → dark + RTL passes.
5. Self-review (§10) against the best site in the category.

## 10. Checklist
A review lens, not a gate — check what serves THIS product; a deliberate, explained exception beats a forced tick.
- [ ] Look fits THIS product; palette from the approved pool; contrast verified; both themes designed
- [ ] Background NOT cream; design NOT all-monochrome (real color story on every page); NO purple or neon anywhere
- [ ] Theme purity: light theme stays light, dark theme stays dark — the opposite family only as text/tiny accents
- [ ] No matte/dusty colors — hues clean and clear, soft = alpha tint of the clear hue, never grayed
- [ ] Layout follows the reference DNA (arrangement borrowed, corners ours); few-colors discipline — no childish multicolor chrome
- [ ] Space resilience: icon+text gaps guaranteed, `min-width: 0` flex text, shortage behaviour (truncate/wrap/stack) defined and stress-tested with long labels
- [ ] Alignment & sizes: everything on-grid and flush, size ladder + icon/text ratios consistent, no clashing stacked extras
- [ ] Original design for THIS product's subject — a signature element of its own, not a recycled generic template
- [ ] Name (if the product had none): brand-new, meaningful, earned from the product — never from the cliché pool to avoid (Nova, Echo, …)
- [ ] Icon: user's own if provided; otherwise generated (if possible) or code-built SVG — bespoke, clean, minimal; never a default/stock favicon
- [ ] Density: content stretches to the container lines, no hollow side margins, no inflated gaps — the page feels composed, not empty
- [ ] Spinners: clean SVGIconify spinner-library picks, accent-tinted — no default spinner look
- [ ] World standards: ≤100ms feedback + optimistic online actions, thumb-zone primaries, gesture/safe-area respect, human microcopy, WCAG AA
- [ ] Size calibration: everything × 0.98 vs standard sites — nothing oversized; targets still ≥ 44px
- [ ] Font: from the priority chain AND truly suited to this product's character
- [ ] Clean & minimal; one focus per view; spacing rhythm; corners 8–12 (big only: dock/modals/hero/avatars/pills)
- [ ] Linework: true 1px, one weight per role, aligned, no doubles; focus rings visible
- [ ] Components in every state (incl. hover + focus-visible); forms labeled & kind; signature card first
- [ ] Complete: skeleton / empty / error / success everywhere; zero layout shift
- [ ] Motion: famous-clean techniques only, jelly springs, transform/opacity, interruptible, reduced-motion path
- [ ] Dock/nav: docked by default (floating GLASS only for online/social apps, always readable, center action flush or none); ONE pill springing between items with jelly stretch + icon pop — never stiff, linear or instant
- [ ] Performance measured: LCP ≤ 1.8s, INP ≤ 200ms, CLS ≤ 0.05 on throttled mid-range; budgets respected; lazy + split; **fast and light on every device**
- [ ] Icons: from SVGIconify, whichever fit the product — clean and consistent, no old/simple packs; one font family; semantic landmarks; full keyboard path
- [ ] (fa) Font by the priority chain (Rubik → Vazirmatn → Sahel → Samim → Estedad → Shabnam → Plex) unless the user named one; RTL logical properties, Jalali, digit policy

---
*AmPa Studio — the web. Clean. Minimal. Simple. Jelly-smooth. Awesome.*
*Web only, condensed. Native Android has its own skill: advanced-modern-ui.*
