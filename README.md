# Advanced Modern UI — AI Skill for Native Android

> **One file that teaches any AI to design beautiful native Android UI.**
> Clean, minimal, simple, complete — a soft-minimal custom design language. **Never Material 3.**
> By **AmPa Studio**

`SKILL.md` in this repo is a ready-to-use AI skill. Give it to Claude, GPT, Gemini, Cursor, Copilot — any AI that builds your app — and it will design and code your UI in this style: clean neutral surfaces (white / gray / black / charcoal), grouped cards (restrained 8–12 radius), a floating pill bottom bar, thin outline icons, quiet accents, generous whitespace — with **jelly-smooth spring animations engineered to never jank or hang**. Colors are completely free: no fixed palette and no forced scheme — monochrome + one accent is a first-class option, full brand color is another; the skill teaches the AI how to pick the right, clean colors for *your* product.

## Quick start (30 seconds)

1. Download **`SKILL.md`** from this repo.
2. Drop it into your project (or paste it into your AI chat / your agent's skills folder).
3. Ask for UI like you normally would — the skill does the rest.

Works with any native Android stack:

| Stack | How the AI applies it |
|---|---|
| **Kotlin + Jetpack Compose** | Custom theme tokens + fully custom composables (no Material components' look) |
| **Kotlin / Java + Views (XML)** | Same design language via custom drawables, styles and layouts |
| Any other Android language | The design rules are stack-agnostic; only the code changes |

**Web is built in — same skill, same language.** A dedicated web section (§5B) covers web-native execution of the identical design system: CSS-token themes shared with Android, hard Core Web Vitals targets (LCP ≤ 1.8s, INP ≤ 200ms, CLS ≤ 0.05), strict JS/CSS/image budgets, and the web's famous clean animations — View Transitions, scroll-driven animations, Motion springs, GSAP ScrollTrigger, Lenis, FLIP — kept jelly-smooth and jank-free. Mini apps follow the web rules.

## Example prompts

- «با این اسکیل، صفحه اصلی اپم رو بساز» — Build my app's home screen using this skill.
- «این صفحه رو طبق اسکیل بازطراحی کن» — Redesign this screen following the skill.
- «یه باتم‌بار شناور کپسولی مثل اسکیل برای اپم بساز» — Make me a floating pill bottom bar like the skill describes.

## What's inside SKILL.md

- The soft-minimal reference style (the baseline) + full creative freedom per product
- A color **method** (not a fixed palette): neutrals + one disciplined accent, contrast rules, light & dark
- Corner discipline: **8–12 radius normally**, big rounding only for important pieces (pill bar, sheets, hero, avatars)
- Android-first rules: custom design system in Compose or Views, edge-to-edge, adaptive icon & splash, predictive back, 60/120fps performance
- Components in full spec, states (loading / empty / error / success) — complete, never half-done
- A **spring-physics motion system** (exact stiffness/damping table) — jelly-smooth, plus a zero-jank performance law for Android: deferred state reads, graphicsLayer animation, stable list keys, sized images, Baseline Profiles
- **Pixel-precise linework** rules (true 1px hairlines, one stroke weight per role, aligned dividers) and a **lightweight-on-every-device** standard: small install size, adaptive quality per device tier, verified smooth even on 2–3GB-RAM phones
- Icon sources (Iconify, Lucide, Phosphor, Tabler…), animation tools (Lottie, Rive, Compose animation), illustration & asset sites
- Persian / RTL rules (Vazirmatn, Jalali dates, mirroring)
- Accessibility minimums + a pre-delivery checklist the AI must pass before calling UI "done"

## The one hard rule

**No Material 3 look — ever.** Native Android code, 100% custom design. Everything else is freedom: the skill exists so the AI produces the *best* UI for *your* product, cleanly and completely, every time.

---
*AmPa Studio — simple, clean, built to last.*
