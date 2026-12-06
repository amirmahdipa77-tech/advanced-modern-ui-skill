---
name: advanced-modern-ui
description: Design and build the BEST possible UI for each product — modern, clean, minimal, simple and complete, with total creative freedom. Android first (native Kotlin / Jetpack Compose with a fully CUSTOM design system — never stock Material 3 looks, never Material 3 visual language), then web and mini apps. Load this skill for ANY UI work. The baseline aesthetic is the soft-minimal reference style: warm off-white or deep charcoal surfaces, white grouped cards with restrained 8–12 radius (big rounding only for important pieces like the pill bottom bar and sheets), floating pill bottom navigation, generous whitespace, one quiet accent. No fixed palette beyond that: choose the right colors for THIS product — clean, minimal, simple, awesome.
---

# Advanced Modern UI — Design Skill

Your only mission: **produce the best UI this product can have.** You are not locked to any palette, style or trend. Every product gets the look that fits IT — chosen freely, executed cleanly. The constant is quality: **clean, minimal, simple, complete, modern** — the level of Linear, Stripe, Apple, Telegram and the best Play Store apps.

## 1. Principles (freedom with taste)

- **Best fit wins.** Dark or light, bold or quiet, playful or serious — decide from the product, its audience and its content. A music app, a finance tool and a kids' game should NOT look alike.
- **Clean and minimal always.** Whatever the direction: remove everything that doesn't earn its place. One clear focus per screen, generous whitespace, calm hierarchy. Minimal is a quality standard, not a style lock.
- **Simple to use.** If a first-time user needs instructions, redesign. Familiar patterns, obvious primary action, no mystery icons.
- **Complete, never half-done.** Every screen ships with its loading, empty, error and success states. Edge cases designed, not discovered.
- **Consistency inside the product.** One design language per app: same components, spacing rhythm, icon family, motion character everywhere.
- **Real icons only** (one family per product, §7) — emoji belong in user content, not in UI chrome.
- **Design both themes** when the product supports it (light + dark), each designed deliberately.
- **The reference look (the house baseline — "مثل همیشه"):** the soft-minimal style of the reference shots — warm off-white background (`#F4F3EF`-like) OR a deep charcoal hero surface (`#1C1C1E`-like) over a white sheet; pure white cards grouped in calm stacks; a **floating pill bottom bar** (white or dark pill, icon+label items, the active item as a filled dark/accent pill, an optional round center action button); big quiet numbers for key figures; thin outline icons; tiny soft semantic accents (a small colored dot or caption, never a colored flood). Every product starts from this calm baseline and only departs from it when its content clearly demands it.
- **Corners are restrained — radius 8–12 is the normal range** for cards, buttons, inputs and images. Big rounding is a privilege reserved for a few important places only: the floating pill bottom bar (full pill), bottom sheets, hero surfaces, avatars and pills/chips. Never make everything bubbly; if in doubt, use 8–12.
- **NEVER Material 3's look.** No stock Material components, no Material color roles pasted everywhere, no FAB-in-corner clichés, no Material ripples-and-elevation language. Android UI here is 100% custom-designed (built with Compose as the toolkit, designed by THIS skill).

## 2. Choosing colors — the method (no fixed palette)

There is NO house palette. Build each product's palette with this method:

1. **Start from the product's world.** Its content, brand, audience and mood pick the hue family (a nature app leans green/earth; a finance app leans deep blue/slate; entertainment can go warmer and bolder).
2. **Structure:** a neutral family (backgrounds, surfaces, text, borders) + **1 primary accent** + at most 1 supporting accent + semantic colors (success/warning/danger) used only for meaning.
3. **Keep it clean:** few colors, used with discipline. Most screens should read as neutrals + one accent. Color is seasoning, not the meal.
4. **Build steps, not random shades:** background → surface → raised surface → border → text-primary → text-secondary. In dark themes, higher surfaces get lighter; in light themes, they get whiter/slightly deeper.
5. **Check harmony and contrast:** text ≥ 4.5:1 on its background, in both themes. Use Radix Colors / Open Color tonal scales as a starting point, then adjust freely.
6. **Learn from the references:** the reference style pairs warm neutrals (off-white, warm grays) or deep charcoal with white and ONE quiet accent — a proven clean combination to start from, not a cage.

Any hue is allowed. What is NOT allowed: colors fighting each other, accent used on everything, unreadable contrast, a different palette per screen.

## 3. Foundations (apply freely, keep the quality)

- **Spacing rhythm:** pick a base unit (4 or 8) and derive all spacing from its multiples. Screen padding typically 16–24. Related things close, unrelated things far — proximity is meaning.
- **Typography:** one family per product (two max: display + text). Clear scale — one display size, titles, body 15–16, captions — line-height 1.5–1.6 for body. Fonts: Inter for Latin, **Vazirmatn for Persian**, or a character font when the product's personality asks for it (games, kids, editorial).
- **Corners & depth:** default radius **8–12** for ordinary elements (cards, buttons, inputs, images); large radius only for important pieces (pill bottom bar, sheets, hero surfaces, avatars, chips). Choose one depth language per product (flat+borders, soft shadows, or layered) — then stay consistent.
- **Grid & layout:** mobile-first; lists for content, grids for visual media; max content width on large screens; safe areas always; touch targets ≥ 48dp on Android.

## 4. ANDROID — the priority platform

Build **native**: Kotlin + Jetpack Compose as the toolkit — but the design is **fully custom, in the reference soft-minimal style. Material 3's visual language is banned**: do not use stock Material components' look (no Material `NavigationBar`, `Card`, `Button`, `FAB`, `TopAppBar` styling, no Material color-role soup, no elevation/ripple language). Compose primitives (`Box`, `Column`, `Row`, `LazyColumn`, gestures, animation) + your own components only. (Using a bare `MaterialTheme` as a token holder is acceptable plumbing; the pixels must never look like Material.)

- **Custom theme file first:** the product's colors, typography and shapes defined once as your own design tokens (e.g. `AppColors`, `AppTypography`) — never ad-hoc values inside screens.
- **The reference layout language:** warm off-white app background; content in white cards of radius **8–12**, grouped with 12–16 gaps; key sections may sit on a deep charcoal hero surface (radius up to ~16–20 — it is an "important place") with white text and big quiet numbers; a **floating pill bottom bar** (16–20 inset from edges, full-pill radius, soft shadow) with icon+label items, the active item filled as a dark/accent pill, and an optional circular center action button slightly raised.
- **Edge-to-edge:** draw behind system bars (`enableEdgeToEdge`), correct insets with `WindowInsets` / `safeDrawingPadding`; status/nav bar icon contrast checked in both themes.
- **Navigation:** the custom pill bottom bar (3–5 destinations) for phones; on tablets/foldables, a matching custom rail or widened layout — never a stretched phone UI. Predictive back enabled and respected.
- **Adaptive layouts:** window size classes (compact/medium/expanded) — list-detail on wide screens, foldable awareness where relevant.
- **Motion the custom way:** Compose `AnimatedContent` / `AnimatedVisibility`, shared-element transitions (`SharedTransitionLayout`), gentle springs (low stiffness) and 200–350ms fades/slides; exits faster than entrances. Press feedback = subtle scale/tint, not Material ripple.
- **System surfaces:** adaptive app icon (foreground/background layers + monochrome themed icon), splash screen via the official SplashScreen API in the product's own style, home-screen widgets (Glance) styled to match, app shortcuts for power actions.
- **Pro details:** correct `contentDescription`s, font scaling without breaking layout, RTL mirroring, haptics on key actions (`HapticFeedbackType`), no jank — animations on transform/alpha, lazy lists keyed.
- **Performance is UI:** 60/120fps scrolling, skeleton loading in surface colors, image loading with Coil (crossfade, placeholders), never a frozen frame.

## 5. Components — build them at pro level

For every product, design these once, as a kit, in the product's own language:
- **Buttons:** primary (one per view), secondary, ghost/text, icon buttons; height 48–52 on mobile; pressed/loading/disabled states all designed.
- **Inputs:** label above the field, helper/error text below, focus clearly visible, error state semantic.
- **Cards & lists:** the product's signature content unit — design it first; everything else follows its language.
- **Sheets & dialogs:** bottom sheet on mobile (drag handle, rounded top), dialog on larger screens; scrim and dismissal behavior standard.
- **Chips, tabs, segmented controls** for filtering/switching — one pattern per product.
- **Feedback:** snackbar/toast for transient messages, inline errors where the user must act, success states with motion (Lottie check or spring) for key completions.
- **States for everything:** loading (skeleton), empty (icon + line + action), error (what happened + retry), offline where relevant.

## 6. Motion & animation (any style — with discipline)

- Motion explains change; it never decorates. Every animation answers "what changed?"
- Budget: micro 100–200ms, screen transitions 250–400ms; animate transform/opacity only; respect reduced-motion settings.
- Pick a motion character per product (snappy / smooth / springy-playful) and keep it everywhere.
- Tools: **Compose animation APIs** (Android first), Motion/Framer Motion + GSAP + anime.js (web), **Lottie/dotLottie** for crafted moments (success, empty, onboarding), **Rive** for interactive/stateful animation.
- Free assets: LottieFiles free tier, Rive community, Iconify animated sets (`svg-spinners`, `line-md`).

## 7. Icons — rules + best sources

One family per product, consistent stroke/fill character, sizes on the spacing rhythm, color inherited from theme. Icon + label for navigation.

| Site | What |
|---|---|
| [Iconify](https://iconify.design) | 200k+ icons, all families below, one API/CDN: `api.iconify.design/{set}/{name}.svg` |
| [Material Symbols](https://fonts.google.com/icons) | Google's icon set — variable weight/fill (icons only; the Material DESIGN language is not used) |
| [Lucide](https://lucide.dev) | clean modern default for web |
| [Phosphor](https://phosphoricons.com) | six weights, very flexible |
| [Heroicons](https://heroicons.com) | clean outline/solid pairs |
| [Tabler Icons](https://tabler.io/icons) | 5,000+ crisp stroke icons, MIT |
| [Simple Icons](https://simpleicons.org) | brand logos as SVG |
| [Remix Icon](https://remixicon.com) | systematic, great for dashboards |
| [SVG Repo](https://www.svgrepo.com) | huge mixed library — check license per icon |
| [Font Awesome Free](https://fontawesome.com) | classic, widely recognized |

Android note: use vector drawables / clean SVG-based custom icon composables with the theme's tint — never hardcoded bitmap colors, never stock Material icon buttons.

## 8. Illustrations, images & assets

- Illustrations: [unDraw](https://undraw.co) (recolorable), [Storyset](https://storyset.com), [Open Peeps](https://www.openpeeps.com), [Humaaans](https://www.humaaans.com), [DrawKit](https://www.drawkit.com), [Blush](https://blush.design) — one style per product, recolored to the product palette.
- Photos: [Openverse](https://openverse.org) (CC), Pexels / Unsplash / Pixabay via API.
- Avatars: DiceBear API (`api.dicebear.com/9.x/{style}/svg?seed=…`) or initials in theme colors.
- Android assets: generate densities via Android Studio vector assets; splash and adaptive icon from the brand mark, tested in circle/squircle masks.

## 9. Tools & references

- **Design:** Figma (standard), [Penpot](https://penpot.app) (free, open-source).
- **Color:** [Radix Colors](https://www.radix-ui.com/colors), [Open Color](https://yeun.github.io/open-color), [Realtime Colors](https://realtimecolors.com).
- **Type:** [type-scale.com](https://type-scale.com), [Utopia](https://utopia.fyi).
- **Study the best:** [Mobbin](https://mobbin.com) (real app flows), the reference style in §1, Apple HIG, Telegram's apps, top apps in the product's own category on the Play Store. Study principles — never copy screens.
- **Build systems:** Jetpack Compose + a fully custom design system (Android — never Material 3's look), shadcn/ui + Radix + Tailwind (web), NativeWind (React Native) — one per product.

## 10. Persian / RTL

- Full RTL mirroring (directional icons mirror, symmetric ones don't), `dir="rtl"` / `LocalLayoutDirection`.
- **Vazirmatn** font; consistent digit policy per product; Jalali dates with a real Jalali library.
- Text expansion ~15% vs English — flexible containers, no fixed-width text boxes.
- Bidi isolation for usernames, URLs and codes inside Persian text.

## 11. Accessibility minimums

Contrast ≥ 4.5:1 (body) in both themes • touch targets ≥ 48dp • visible focus/pressed states • labels/contentDescriptions on all interactive elements • state never conveyed by color alone • layout survives 1.3× font scaling.

## 12. Workflow

1. **Understand the product** — audience, content, the one primary action per screen, the feeling it should give.
2. **Choose the direction freely** — palette by the §2 method, corner/depth/icon/motion character. Write them down as this product's mini design system BEFORE building screens.
3. **Android first** when the product is an app: theme file (colors/type/shapes) → core components → screens → adaptive layouts → widgets/icon/splash.
4. **Design the signature content unit first** (the card/row the app lives on); derive the rest from it.
5. **States, dark theme, RTL pass, motion pass** — in that order, before calling it done.
6. **Self-review (§13).** Compare against the best app in the category. If it wouldn't sit proudly next to it, keep polishing.

## 13. Pre-delivery checklist

- [ ] The look fits THIS product — not a template, not another app's clothes
- [ ] Palette built by the method: neutrals + disciplined accent(s), contrast passing, both themes designed
- [ ] Clean and minimal: nothing on screen without a job; one focus per screen
- [ ] Simple: a new user succeeds without instructions
- [ ] Complete: loading / empty / error / success / offline states all designed
- [ ] One icon family, one font family, one motion character — everywhere
- [ ] Android: fully custom design (zero Material 3 look), custom theme tokens, edge-to-edge, floating pill bottom bar, adaptive icon + splash, predictive back, no jank
- [ ] Spacing rhythm consistent; touch targets ≥ 48dp
- [ ] (fa) Vazirmatn, RTL, Jalali, digit policy
- [ ] Final test: open the best competitor — does ours look at home beside it?

---
*AmPa Studio — the best UI for every product. Clean. Minimal. Simple. Awesome.*
