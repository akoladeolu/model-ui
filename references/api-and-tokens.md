# Model UI (`model-ui`) — Complete API & Design Token Reference

> Generated directly from `packages/ui`. Linked from [`../SKILL.md`](../SKILL.md) and [`../AGENTS.md`](../AGENTS.md).

---

## Table of Contents

1. [Package Entry Points](#1-package-entry-points)
2. [`defineSiteConfig` & `siteConfigSchema`](#2-definesiteconfig--siteconfigschema)
3. [Accent Presets, Custom Hex & CSS Var Utilities](#3-accent-presets-custom-hex--css-var-utilities)
4. [`--t-*` CSS Custom Properties & Tailwind v4 Layer](#4---t--css-custom-properties--tailwind-v4-layer)
5. [Content Data Types](#5-content-data-types)
6. [Server-Safe Primitives (`model-ui`)](#6-server-safe-primitives-model-ui)
7. [Server-Safe Blocks (`model-ui`)](#7-server-safe-blocks-model-ui)
8. [Client Islands (`model-ui/client`)](#8-client-islands-model-uiclient)
9. [Canonical Page Templates (`model-ui`)](#9-canonical-page-templates-model-ui)

---

## 1. Package Entry Points

| Import Specifier | Environment | Description |
| :--- | :--- | :--- |
| `model-ui` | Server & Client | Full server-safe entry point: config helpers, content types, primitives, blocks, and the 4 page templates. |
| `model-ui/config` | Server & Client (No React) | Pure Zod schema, `defineSiteConfig`, accent presets, and CSS variable serializers. |
| `model-ui/client` | `"use client"` | Interactive client islands: `ThemeProvider`, `ThemeToggle`, `Clock`, filters, share modal, engagement bar, and comments. |
| `model-ui/styles.css` | CSS | Complete stylesheet importing `tokens.css`, `@font-face` (`Caveat` & `Piazzolla`), and all `.t-*` component classes. |
| `model-ui/tokens.css` | CSS | Standalone `--t-*` design tokens (light mode, dark mode, OS color-scheme media query, reduced motion). |
| `model-ui/tailwind.css` | CSS (Tailwind v4) | Optional Tailwind CSS v4 `@theme`, `@custom-variant dark`, `.prose`/`.model-prose` base styles, and `@utility` helpers. |
| `model-ui/fonts/*` | Asset | Bundled variable fonts: `Caveat-VariableFont_wght.ttf` and `Piazzolla-VariableFont_opsz,wght.ttf`. |

---

## 2. `defineSiteConfig` & `siteConfigSchema`

Imported from `model-ui` or `model-ui/config`:

```ts
import {
  defineSiteConfig,
  siteConfigSchema,
  imageRefSchema,
  customAccentSchema,
  isValidIanaZone,
  type SiteConfig,
  type SiteConfigInput,
  type ImageRef,
  type CustomAccent,
} from "model-ui";
```

### Schema Shape & Defaults

```ts
type ImageRef = {
  src: string;      // min length 1
  alt?: string;     // default: ""
  width?: number;   // positive integer
  height?: number;  // positive integer
};

type CustomAccent = {
  hex: string;             // /^#([0-9a-fA-F]{3}|[0-9a-fA-F]{6})$/
  wordmarkAlpha?: number;  // 0.05..1 (auto-computed via WCAG luminance if omitted)
  ringAlpha?: number;      // 0.10..1 (auto-computed if omitted)
  selectionAlpha?: number; // 0.05..1 (auto-computed if omitted)
};

type SiteConfigInput = {
  brand: {
    /** Full brand or person name (e.g. "Studio Apex") */
    name: string; // min 1 char
    /** Short dock-tab & article byline mark (e.g. "apex.") */
    logo: string; // min 1 char
    /** 1–3 character monogram for avatars and fallback banners (e.g. "SA") */
    monogram: string; // 1..3 chars
    /** Giant footer wordmark text — max 12 graphemes ([...s].length <= 12) */
    wordmark: string;
    /** Hero tagline / role description */
    tagline: string; // min 1 char
    /** Optional avatar image for DockNav */
    avatar?: ImageRef;
    /** Footer headline override (default: "Let's build something people actually use.") */
    footerHeadline?: string;
    /** Footer CTA button label (default: "Get in touch") */
    footerCtaLabel?: string;
  };
  location?: {
    /** City label displayed uppercase next to live clock (e.g. "LONDON") */
    city: string;
    /** Validated via Intl.DateTimeFormat IANA timeZone check (e.g. "Europe/London") */
    timeZone: string;
    /** BCP 47 locale tag for weekday/time formatting (default: "en-US") */
    locale?: string;
  };
  theme?: {
    /** Preset name or CustomAccent (default: "lime") */
    accent?: "lime" | "cyan" | "amber" | "violet" | "mono" | CustomAccent;
    /** Initial color mode preference (default: "system") */
    defaultMode?: "light" | "dark" | "system";
    /** Optional CSS font-family overrides (e.g. from next/font CSS variables) */
    fonts?: {
      sans?: string;
      hand?: string;
      prose?: string;
      mono?: string;
    };
  };
  /** Primary DockNav links (default: [{ label: "projects", href: "/#projects" }, { label: "blog", href: "/blog" }]) */
  nav?: Array<{ label: string; href: string }>;
  /** Optional social links rendered in DockNav and Footer */
  socials?: {
    github?: string;   // valid URL
    x?: string;        // valid URL
    linkedin?: string; // valid URL
    email?: string;    // valid email address (wires mailto: CTA in Footer & CaseStudyTemplate)
  };
  seo?: {
    /** Canonical base URL used for share links (e.g. "https://www.akolade.space/resources") */
    siteUrl?: string;
    ogImage?: string;
  };
};
```

### Helper Functions

- `defineSiteConfig(input: SiteConfigInput): SiteConfig` — Parses and validates `input` via `siteConfigSchema.parse(input)` and populates all defaults.
- `siteConfigSchema.safeParse(raw)` — Non-throwing Zod validation useful for live editors or form inputs.
- `isValidIanaZone(tz: string): boolean` — Validates an IANA timezone identifier via `Intl.DateTimeFormat`.

### Example `src/site.config.ts`

```ts
import { defineSiteConfig } from "model-ui";

export const siteConfig = defineSiteConfig({
  brand: {
    name: "Studio Apex",
    logo: "apex.",
    monogram: "SA",
    wordmark: "studioapex",
    tagline: "Design systems, distributed tooling, and tactile interfaces.",
  },
  location: {
    city: "LONDON",
    timeZone: "Europe/London",
    locale: "en-GB",
  },
  theme: {
    accent: "cyan",
    defaultMode: "system",
  },
  nav: [
    { label: "projects", href: "/#projects" },
    { label: "blog", href: "/blog" },
  ],
  socials: {
    github: "https://github.com/akoladeolu/model-ui",
    email: "hello@akolade.space",
  },
  seo: {
    siteUrl: "https://www.akolade.space/resources",
  },
});
```

---

## 3. Accent Presets, Custom Hex & CSS Var Utilities

Imported from `model-ui` or `model-ui/config`:

```ts
import {
  ACCENT_PRESETS,
  PRESET_NAMES,
  resolveAccent,
  toCssVars,
  toCssVarStyleText,
  parseHexToRgb,
  relativeLuminance,
  type PresetName,
  type AccentPreset,
  type ResolvedAccent,
} from "model-ui";
```

### Built-In Luminance-Balanced Presets (`ACCENT_PRESETS`)

| Preset (`PresetName`) | Label | Hex | RGB | `wordmarkAlpha` | `ringAlpha` | `selectionAlpha` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `cyan` | Electric Cyan | `#22d3ee` | `[34, 211, 238]` | `0.26` | `0.50` | `0.22` |
| `lime` | Signature Lime | `#bef264` | `[190, 242, 100]` | `0.30` | `0.55` | `0.25` |
| `amber` | Sunset Amber | `#fbbf24` | `[251, 191, 36]` | `0.26` | `0.55` | `0.24` |
| `violet` | Neo Violet | `#a78bfa` | `[167, 139, 250]` | `0.34` | `0.50` | `0.24` |
| `mono` | Studio Monochrome | `#ffffff` | `[255, 255, 255]` | `0.14` | `0.35` | `0.16` |

### Custom Hex Auto-Luminance Calculation

When `theme.accent` is `{ hex: "#ff5c00" }` without explicit alphas, `resolveAccent` computes WCAG `relativeLuminance([r, g, b])` (`lum` in `0..1`) and balances visibility on the `#0d0e0e` dark footer stage:

- `wordmarkAlpha`: `lum > 0.85 ? 0.16 : lum > 0.55 ? 0.26 : lum > 0.25 ? 0.34 : 0.44`
- `ringAlpha`: `lum > 0.85 ? 0.38 : 0.52`
- `selectionAlpha`: `lum > 0.85 ? 0.18 : 0.24`

### CSS Variable Serialization

`toCssVars(config: SiteConfig): Record<string, string>` emits:
- `--t-brand-accent`: `<hex>`
- `--t-brand-accent-rgb`: `<r> <g> <b>`
- `--t-brand-accent-wordmark`: `rgb(<r> <g> <b> / <wordmarkAlpha>)`
- `--t-brand-accent-ring`: `rgb(<r> <g> <b> / <ringAlpha>)`
- `--t-brand-accent-selection`: `rgb(<r> <g> <b> / <selectionAlpha>)`
- `--t-accent`: `rgb(<r> <g> <b> / <wordmarkAlpha>)`
- `--t-font-sans`, `--t-font-hand`, `--t-font-prose`, `--t-font-mono` (when `config.theme.fonts` is set)

`toCssVarStyleText(config: SiteConfig): string` wraps `toCssVars(config)` in a `:root { ... }` stylesheet block (used server-side by `<ThemeStyle />`).

> **Accent Restraint Rule:** Never apply `--t-brand-accent*` to buttons, badges, pills, headings, or cards. It is reserved strictly for `<Wordmark />`, `<Clock />` status dot, `::selection`, and `:focus-visible`.

---

## 4. `--t-*` CSS Custom Properties & Tailwind v4 Layer

Defined in `packages/ui/src/styles/tokens.css` (included automatically by `import "model-ui/styles.css"`). Dark mode activates on `:root.dark`, `:root[data-theme="dark"]`, `.t-dark`, or `@media (prefers-color-scheme: dark)` when `:root:not([data-theme="light"])`.

### A. Core Surface & Ink Primitives

| Token | Light Mode | Dark Mode | Purpose |
| :--- | :--- | :--- | :--- |
| `--t-ink` | `#151515` | `#efefef` | Primary ink — text, active states |
| `--t-ink-warm` | `#302f2d` | `#e4e2dd` | Long-form article prose body |
| `--t-paper` | `#efefef` | `#0d0e0e` | Home (`/`) & Case Study (`/projects/[slug]`) canvas |
| `--t-paper-reading` | `#fbfbfb` | `#111212` | Brighter reading canvas (`/blog`, `/blog/[slug]`) |
| `--t-white` | `#ffffff` | `#1c1e1e` | Polaroid frames, sticker borders, raised inputs |
| `--t-well` | `#f5f5f5` | `#151717` | Inset card wells, segmented control track |
| `--t-bubble` | `#fafafa` | `#181a1a` | Comment speech bubbles |
| `--t-night` | `#0d0e0e` | `#080909` | Footer dark stage |
| `--t-cta-top` | `#2a2a2a` | `#f5f5f5` | Primary CTA gradient top |
| `--t-cta-bottom` | `#111111` | `#d8d8d8` | Primary CTA gradient bottom |
| `--t-cta-fg` | `#ffffff` | `#151515` | Primary CTA foreground |
| `--t-danger` | `#ef4444` | `#ef4444` | Active heart / validation error state |

### B. Ink Opacity Ramp (Hierarchy is Opacity, Never Hue)

| Token | Light Mode | Dark Mode |
| :--- | :--- | :--- |
| `--t-ink-3` | `rgb(21 21 21 / 0.03)` | `rgb(239 239 239 / 0.04)` |
| `--t-ink-5` | `rgb(21 21 21 / 0.05)` | `rgb(239 239 239 / 0.07)` |
| `--t-ink-10` | `rgb(21 21 21 / 0.10)` | `rgb(239 239 239 / 0.12)` |
| `--t-ink-15` | `rgb(21 21 21 / 0.15)` | `rgb(239 239 239 / 0.16)` |
| `--t-ink-20` | `rgb(21 21 21 / 0.20)` | `rgb(239 239 239 / 0.22)` |
| `--t-ink-30` | `rgb(21 21 21 / 0.30)` | `rgb(239 239 239 / 0.32)` |
| `--t-ink-35` | `rgb(0 0 0 / 0.35)` | `rgb(239 239 239 / 0.38)` |
| `--t-ink-40` | `rgb(0 0 0 / 0.40)` | `rgb(239 239 239 / 0.45)` |
| `--t-ink-50` | `rgb(21 21 21 / 0.50)` | `rgb(239 239 239 / 0.55)` |
| `--t-ink-60` | `rgb(21 21 21 / 0.60)` | `rgb(239 239 239 / 0.64)` |
| `--t-ink-65` | `rgb(21 21 21 / 0.65)` | `rgb(239 239 239 / 0.70)` |
| `--t-ink-70` | `rgb(21 21 21 / 0.70)` | `rgb(239 239 239 / 0.76)` |
| `--t-ink-80` | `rgb(21 21 21 / 0.80)` | `rgb(239 239 239 / 0.85)` |

Additional translucent helpers: `--t-paper-10`, `--t-paper-65`, `--t-white-10`, `--t-white-20`, `--t-white-45`, `--t-white-55`, `--t-white-75`, `--t-white-90`.

### C. Semantic Color Aliases

- Canvas & Foreground: `--t-bg` (`var(--t-paper)`), `--t-bg-reading` (`var(--t-paper-reading)`), `--t-fg` (`var(--t-ink)`), `--t-fg-prose` (`var(--t-ink-warm)`), `--t-fg-muted` (`var(--t-ink-65)`), `--t-fg-subtle` (`var(--t-ink-50)`), `--t-fg-faint` (`var(--t-ink-35)`).
- Surfaces & Chrome: `--t-surface` (`var(--t-well)`), `--t-surface-raised` (`var(--t-white)`), `--t-surface-bubble` (`var(--t-bubble)`), `--t-surface-glass`, `--t-frame`, `--t-nav-bg`, `--t-nav-fg`, `--t-nav-border`, `--t-chip`, `--t-chip-hover`.
- Dividers & Overlays: `--t-rule` (dashed rails & divider borders), `--t-hairline` (list separators & inputs), `--t-hatch` (`-45deg` diagonal strokes), `--t-overlay` (modal backdrop), `--t-inverse-bg`, `--t-inverse-fg`, `--t-stage-bg`, `--t-stage-fg`.

### D. Typography, Spacing, Layout, Radius, Elevation & Motion

- **Font Stacks (3 Type Voices + Mono):**
  - `--t-font-sans`: `-apple-system, BlinkMacSystemFont, "SF Pro Display", "Inter Variable", "Inter", "Segoe UI", sans-serif`
  - `--t-font-hand`: `"Caveat", "Segoe Print", cursive`
  - `--t-font-prose` / `--t-font-prose-display`: `"Piazzolla", Georgia, serif`
  - `--t-font-mono`: `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace`
- **Tracking:** `--t-tracking-body` (`-0.3px`), `--t-tracking-copy` (`-0.035em`), `--t-tracking-display` (`-0.06em`), `--t-tracking-tighter` (`-0.065em`), `--t-tracking-wordmark` (`-0.09em`), `--t-tracking-eyebrow` (`0.08em`).
- **Type Scale:** `--t-text-micro` (`11px`), `--t-text-xs` (`0.75rem`), `--t-text-sm` (`0.875rem`), `--t-text-btn` (`0.9375rem`), `--t-text-md` (`1rem`), `--t-text-lg` (`1.125rem`), `--t-text-xl` (`1.25rem`), `--t-text-2xl` (`1.5rem`), `--t-text-3xl` (`1.875rem`), `--t-text-4xl` (`2.25rem`), `--t-text-5xl` (`3rem`), `--t-text-6xl` (`3.75rem`), `--t-text-display` (`clamp(1.75rem, 4vw, 2.1rem)`), `--t-text-closing` (`clamp(2.5rem, 4vw, 3rem)`), `--t-text-wordmark` (`clamp(5rem, 44vw, 28rem)`).
- **Line Heights & Weights:** `--t-leading-display` (`0.8`), `--t-leading-tight` (`1.05`), `--t-leading-heading` (`1.2`), `--t-leading-copy` (`1.45`), `--t-leading-normal` (`1.5`), `--t-leading-relaxed` (`1.625`), `--t-leading-prose` (`1.8`); `--t-weight-regular` (`400`), `--t-weight-medium` (`500`), `--t-weight-semibold` (`600`), `--t-weight-bold` (`700`).
- **Spacing (4px grid):** `--t-space-1` (`0.25rem`), `--t-space-2` (`0.5rem`), `--t-space-3` (`0.75rem`), `--t-space-4` (`1rem`), `--t-space-5` (`1.25rem`), `--t-space-6` (`1.5rem`), `--t-space-7` (`1.75rem`), `--t-space-8` (`2rem`), `--t-space-10` (`2.5rem`), `--t-space-12` (`3rem`), `--t-space-16` (`4rem`), `--t-space-24` (`6rem`), `--t-space-32` (`8rem`).
- **Layout Measures & Rails:**
  - `--t-column`: `55rem` (`880px` — Home & Blog Index)
  - `--t-case-width`: `56rem` (`896px` — Case Study)
  - `--t-nav-width`: `50rem` (`800px` — DockNav)
  - `--t-prose`: `42rem`, `--t-list`: `48rem` (`768px`), `--t-modal-width`: `24rem` (`384px`)
  - `--t-gutter`: `1rem`, `--t-gutter-lg`: `2.5rem`
  - `--t-rail-offset`: `25rem` (narrow vertical dashed rails), `--t-rail-offset-wide`: `10rem` (wide case study rails)
  - `--t-divider-h`: `4rem` (`64px` hatched section divider height)
- **Radii:** `--t-radius-2xs` (`0.25rem`), `--t-radius-xs` (`0.375rem`), `--t-radius-sm` (`0.5rem`), `--t-radius-lg` (`0.75rem`), `--t-radius-xl` (`1rem`), `--t-radius-2xl` (`1.5rem`), `--t-radius-tab` (`26px`), `--t-radius-pill` (`9999px`).
- **Shadows:** `--t-shadow-nav`, `--t-shadow-button`, `--t-shadow-polaroid`, `--t-shadow-panel`, `--t-shadow-modal`, `--t-shadow-pop`, `--t-shadow-inset`, `--t-shadow-sticker`.
- **Motion (zeroed automatically under `prefers-reduced-motion: reduce`):** `--t-ease-out`, `--t-ease-standard`, `--t-ease-reveal` (`cubic-bezier(0.22, 1, 0.36, 1)`), `--t-dur-fast` (`150ms`), `--t-dur-base` (`300ms`), `--t-dur-slow` (`500ms`), `--t-dur-reveal` (`700ms`), `--t-reveal-distance` (`16px`), `--t-stagger` (`80ms`).

### E. Optional Tailwind CSS v4 Layer (`model-ui/tailwind.css`)

```css
@import "tailwindcss";
@import "model-ui/tailwind.css";
```

Provides `@theme` tokens (`bg-light`, `bg-reading`, `bg-well`, `bg-night`, `text-base/65`, `font-sans`, `font-hand`, `font-prose`, `font-mono`) plus `@utility` classes: `serif`, `border-long-dashed`, `border-long-dashed2`, `bg-hatch`, and `bg-dotgrid`.

---

## 5. Content Data Types

Imported from `model-ui`:

```ts
import type {
  Project,
  ProjectFeature,
  Post,
  CommentItem,
  PolaroidItem,
  ArcGalleryItem,
  ToolBadgeItem,
} from "model-ui";
```

```ts
interface ProjectFeature {
  title?: string;
  body: string;
}

interface Project {
  slug: string;
  title: string;
  subtitle: string;
  description?: string;
  year: string;
  tags: string[];
  category: string;
  liveUrl?: string;
  codeUrl?: string;
  cover?: ImageRef;
  gradient?: [string, string]; // CSS gradient fallback when cover is omitted
  monogram?: string;           // 1–3 char fallback inside card & case study hero
  challenge: string;
  solution: string;
  impact: string[];
  features: ProjectFeature[];
  stack: string[];
  lessons: string[];
}

interface Post {
  slug: string;
  title: string;
  description: string;
  date: string;
  readMinutes: number;
  reads?: number;
  likes?: number;
  comments?: number;
  shares?: number;
  tags: string[];
  cover?: ImageRef;
  gradient?: [string, string];
  content?: ReactNode;
}

interface CommentItem {
  id: string;
  author: string;
  avatar?: ImageRef;
  date: string;
  body: string;
  likes?: number;
  replies?: CommentItem[];
}

interface PolaroidItem {
  id?: string;
  caption: string;
  image?: ImageRef;
  gradient?: [string, string];
  rotationDeg?: number;
}

interface ArcGalleryItem {
  id?: string;
  image?: ImageRef;
  gradient?: [string, string];
  alt?: string;
}

interface ToolBadgeItem {
  label: string;
  color?: string;
}
```

---

## 6. Server-Safe Primitives (`model-ui`)

All primitives render cleanly in React Server Components without `"use client"`.

| Component | Props | Notes |
| :--- | :--- | :--- |
| `ThemeStyle` | `{ config: SiteConfig; storageKey?: string }` | Place inside `<head>`. Injects `<style id="model-ui-theme-vars">` + zero-flash `<script id="model-ui-theme-init">` (`storageKey` defaults to `"model-ui-theme"`). |
| `Page` | `{ surface?: "paper" \| "reading"; rails?: "narrow" \| "wide" \| "none"; className?: string; children: ReactNode }` | Root page wrapper (`surface="paper"` + `rails="narrow"` default). |
| `Column` | `{ pad?: boolean; id?: string; as?: "div" \| "section" \| "main" \| "header"; style?: CSSProperties; className?: string; children?: ReactNode }` | `880px` centered content measure (`.t-column`, optional `.t-pad`). |
| `Rails` | `{ variant?: "narrow" \| "wide"; className?: string; children: ReactNode }` | Standalone vertical long-dashed rail wrapper (`25rem` narrow / `10rem` wide). |
| `Section` | `{ size?: "default" \| "lg"; pad?: boolean; column?: boolean; id?: string; style?: CSSProperties; className?: string; children?: ReactNode }` | Vertical rhythm section block (`.t-section` / `.t-section--lg`). |
| `HatchDivider` | `{ className?: string }` | `64px` tall `-45deg` diagonal hatch band between horizontal long-dashed rules (`aria-hidden="true"`). |
| `Button` | `{ variant?: "cta" \| "light" \| "surface" \| "solid" \| "ghost"; size?: "default" \| "lg"; href?: string; onClick?: () => void; type?: "button" \| "submit"; disabled?: boolean; orb?: ReactNode; className?: string; style?: CSSProperties; children: ReactNode }` | Renders `<a>` when `href` is passed, otherwise `<button>`. Never uses brand accent. |
| `Pill` | `{ variant?: "pill-tag" \| "tag" \| "feed-tag"; className?: string; children: ReactNode }` | Monochrome metadata tag pill. |
| `Chip` | `{ className?: string; children: ReactNode }` | Compact card tag chip (`.t-chip`). |
| `Badge` | `{ className?: string; children: ReactNode }` | Year / status badge (`.t-badge`). |
| `Eyebrow` | `{ className?: string; children: ReactNode }` | Uppercase tracked eyebrow label (`.t-eyebrow`). |
| `Display` | `{ as?: "h1" \| "h2" \| "p"; className?: string; children: ReactNode }` | Tight display heading (`-0.06em` tracking, `0.8` line-height). |
| `ScriptHeading` | `{ as?: "h1" \| "h2" \| "h3" \| "p"; size?: "default" \| "xl"; style?: CSSProperties; className?: string; children: ReactNode }` | `Caveat` handwritten heading (`.t-script-heading`). |
| `MonoMeta` | `{ as?: "span" \| "time" \| "div"; className?: string; style?: CSSProperties; children: ReactNode }` | `11px` monospace metadata text (`.t-mono-meta`). |
| `Prose` | `{ className?: string; children: ReactNode }` | Long-form article wrapper (`.t-prose model-prose`) using `Piazzolla` headings. |
| `Panel` | `{ variant?: "default" \| "card"; style?: CSSProperties; className?: string; children: ReactNode }` | Rounded elevated surface container (`.t-panel` / `.t-panel--card`). |
| `Sticker` | `{ src: string; alt?: string; className?: string }` | Inline tactile icon tilted `-7deg` with `3px` frame border (`.t-sticker`). |
| `Wordmark` | `{ text: string; className?: string }` | Fit-to-width cropped footer watermark; computes `--chars` grapheme count (`[...text].length`) for CSS container query scaling. |
| `cx` | `(...classes: Array<string \| false \| null \| undefined>) => string` | Lightweight className joiner. |

---

## 7. Server-Safe Blocks (`model-ui`)

Composable page sections built from primitives and client islands:

- **`SiteShell`**:
  ```ts
  {
    config: SiteConfig;
    surface?: "paper" | "reading";     // default: "paper"
    rails?: "narrow" | "wide" | "none"; // default: "narrow"
    activePath?: string;
    hideFooter?: boolean;              // default: false (CaseStudyTemplate sets true)
    children: ReactNode;
  }
  ```
  Wraps `<Page>`, `<DockNav>`, `children`, and `<Footer>`.
- **`DockNav`**:
  `{ config: SiteConfig; activePath?: string; staticPosition?: boolean; className?: string }` — Top fixed dock-tab bar (`800px` max width, `26px` bottom corners) with brand avatar/logo mark, `config.nav` links, `<ThemeToggle />`, and X/GitHub icon links.
- **`Hero`**:
  ```ts
  {
    config: SiteConfig;
    headline?: ReactNode;
    subline?: ReactNode;
    trailingLine?: ReactNode | null; // pass null to hide
    lede?: ReactNode | null;         // pass null to hide
    badges?: ToolBadgeItem[];
    ctaLabel?: string;               // default: "explore work"
    ctaHref?: string;                // default: "#projects"
    secondaryActions?: ReactNode;
    illustration?: ReactNode;
  }
  ```
- **`ArcGallery`**: `{ items?: ArcGalleryItem[]; height?: number | string; className?: string }` — 3D rotating card ring (pauses automatically under `prefers-reduced-motion: reduce`).
- **`Statement`**: `{ children: ReactNode; className?: string }` — Large `Caveat` handwritten statement paragraph supporting inline `<Sticker />` elements.
- **`Polaroids`**: `{ items?: PolaroidItem[]; heading?: string }` — Fan of 5 tilted polaroid frames (`-10deg` to `+8deg`, default heading `"off screen."`) that un-tilt on hover/focus with word-by-word blur-reveal pill captions.
- **`ContributionHeatmap`**: `{ totalContributions?: string | number; subtitle?: string; weeks?: number; values?: number[]; className?: string }` — Deterministic contribution grid (uses integer Knuth multiplicative hash when `values` is omitted — never `Math.random()`, zero SSR hydration mismatch).
- **`PostList`**: `{ posts: Post[]; blogBasePath?: string }` — Compact home-page writing list (`blogBasePath` defaults to `"/blog"`).
- **`Footer`**: `{ config: SiteConfig; year?: number; className?: string }` — Dark `#0d0e0e` stage with dot-grid texture, `config.brand.footerHeadline`, `mailto:` CTA button, copyright, `<Clock />` (when `config.location` is configured), social links, and giant `<Wordmark />`.
- **`Pagination`**: `{ currentPage?: number; totalPages?: number; prevHref?: string; nextHref?: string }` — Accessible Previous / Page status / Next bar.

---

## 8. Client Islands (`model-ui/client`)

Imported exclusively from `model-ui/client`:

```ts
import {
  ThemeProvider,
  ThemeToggle,
  useTheme,
  applyDomTheme,
  readDomTheme,
  Clock,
  SegmentedFilter,
  FilterPills,
  FilterableProjectGrid,
  FilterableBlogFeed,
  ActionOrbs,
  EngageBar,
  ShareModal,
  CommentThread,
  ArticleInteractiveShell,
  type ColorMode,
} from "model-ui/client";
```

| Export | Signature / Props | Behavior |
| :--- | :--- | :--- |
| `ThemeProvider` | `{ defaultMode?: "light" \| "dark" \| "system"; storageKey?: string; children: ReactNode }` | Zero-dependency dark mode context provider syncing `data-theme`, `.dark`, and `localStorage`. |
| `useTheme` | `() => { mode: ColorMode; setMode: (m: ColorMode) => void; toggleMode: () => void }` | Reads/toggles active color mode (includes DOM fallback even outside `ThemeProvider`). |
| `ThemeToggle` | `{ className?: string; label?: string }` | Sun/moon icon button bound to `useTheme().toggleMode`. |
| `applyDomTheme` / `readDomTheme` | `applyDomTheme(mode: ColorMode)` / `readDomTheme(fallback?: ColorMode): ColorMode` | Low-level DOM helpers for `document.documentElement` theme state. |
| `Clock` | `{ city: string; timeZone: string; locale?: string; showStatusDot?: boolean; className?: string }` | Hydration-safe live ticker: renders `--:--` during SSR, updates every 30s on client via `Intl.DateTimeFormat`, pauses while tab is hidden, and renders `--t-brand-accent` `.t-status-dot`. |
| `SegmentedFilter` | `{ options: Array<{ label: string; value: string }>; value?: string; defaultValue?: string; onChange?: (next: string) => void; ariaLabel?: string; className?: string }` | Controlled or uncontrolled inset segmented control. |
| `FilterPills` | `{ tags: string[]; value?: string; defaultValue?: string; onChange?: (tag: string) => void; ariaLabel?: string; className?: string }` | Tag filter bar prepending an `"All"` (`"all"`) pill. |
| `FilterableProjectGrid` | `{ projects: Project[]; caseStudyBasePath?: string }` | Category-filtered 2-column project grid with inset `.t-card__well` hover rounding (`0px` → `24px`) and `+N` tag overflow chips. |
| `FilterableBlogFeed` | `{ posts: Post[]; blogBasePath?: string }` | Tag-filtered blog index feed with cover/gradient thumbnails, read counts, likes, and comment counts. |
| `ActionOrbs` | `{ liked?: boolean; bookmarked?: boolean; onToggleLike?: () => void; onToggleBookmark?: () => void; onShare?: () => void }` | Top-of-article circular like, bookmark, and share buttons. |
| `EngageBar` | `{ liked: boolean; likeCount: number; commentCount: number; shareCount?: number; commentsOpen: boolean; onToggleLike: () => void; onToggleComments: () => void; onShare: () => void }` | Bottom-of-article pill bar for likes, collapsible comments, and share count. |
| `ShareModal` | `{ open: boolean; onClose: () => void; url: string; title?: string }` | Accessible dialog (`Escape` & backdrop dismiss) with Copy link, Share on X, and Share on WhatsApp actions. |
| `CommentThread` | `{ comments: CommentItem[]; onAddComment?: (author: string, body: string) => void }` | Interactive comment form + speech-bubble comment thread with nested replies. |
| `ArticleInteractiveShell` | `{ author: string; readMinutes: number; date: string; reads?: number; initialLikes?: number; initialShares?: number; shareUrl: string; shareTitle: string; tags: string[]; comments?: CommentItem[]; onLike?: (liked: boolean) => void; onBookmark?: (bookmarked: boolean) => void; onComment?: (author: string, body: string) => void; children: ReactNode }` | Orchestrates article byline, `ActionOrbs`, body `children`, tags, `EngageBar`, `CommentThread`, and `ShareModal`. |

---

## 9. Canonical Page Templates (`model-ui`)

### A. `HomeTemplate` (`/`)
- **Surface & Rails:** `surface="paper"` (`#efefef`), `rails="narrow"` (`25rem`), `Footer` visible.
- **Props:**
  ```ts
  {
    config: SiteConfig;
    projects: Project[];
    posts: Post[];
    heroHeadline?: ReactNode;
    heroSubline?: ReactNode;
    heroTrailingLine?: ReactNode;
    heroLede?: ReactNode;
    heroBadges?: ToolBadgeItem[];
    heroCtaLabel?: string;             // default: "explore work"
    heroCtaHref?: string;              // default: "#projects"
    heroSecondaryActions?: ReactNode;
    statementContent?: ReactNode;
    polaroids?: PolaroidItem[];
    arcItems?: ArcGalleryItem[];
    totalContributions?: string | number; // default: "2,534"
    caseStudyBasePath?: string;        // default: "/projects"
    blogBasePath?: string;             // default: "/blog"
    extraSections?: ReactNode;
    withShell?: boolean;               // default: true
  }
  ```

### B. `BlogIndexTemplate` (`/blog`)
- **Surface & Rails:** `surface="reading"` (`#fbfbfb`), `rails="narrow"` (`25rem`), `Footer` visible.
- **Props:**
  ```ts
  {
    config: SiteConfig;
    posts: Post[];
    heroTitle?: string;    // default: "thoughts." (rendered in Caveat)
    heroSub?: string;      // default: "thoughts on design, systems engineering, and everything in between."
    currentPage?: number;  // default: 1
    totalPages?: number;   // default: 1
    prevHref?: string;
    nextHref?: string;
    blogBasePath?: string; // default: "/blog"
    withShell?: boolean;   // default: true
  }
  ```

### C. `BlogPostTemplate` (`/blog/[slug]`)
- **Surface & Rails:** `surface="reading"` (`#fbfbfb`), `rails="narrow"` (`25rem`), `Footer` visible.
- **Props:**
  ```ts
  {
    config: SiteConfig;
    post: Post;
    comments?: CommentItem[];
    backHref?: string;     // default: "/blog"
    backLabel?: string;    // default: "Back to Blog"
    onLike?: (liked: boolean) => void;
    onBookmark?: (bookmarked: boolean) => void;
    onComment?: (author: string, body: string) => void;
    withShell?: boolean;   // default: true
    children?: ReactNode;  // rendered inside <Prose>; falls back to post.content
  }
  ```

### D. `CaseStudyTemplate` (`/projects/[slug]`)
- **Surface & Rails:** `surface="paper"` (`#efefef`), `rails="wide"` (`10rem` around `896px` column), `hideFooter={true}` (uses dedicated inline `.t-case__cta` block instead).
- **Props:**
  ```ts
  {
    config: SiteConfig;
    project: Project;
    backHref?: string;   // default: "/#projects"
    backLabel?: string;  // default: "Back to Projects"
    ctaTitle?: string;   // default: "Interested in working together?"
    ctaSub?: string;     // default: "Let's build something amazing."
    ctaLabel?: string;   // default: "Get in Touch"
    ctaHref?: string;    // default: mailto:${config.socials.email} or "/#contact"
    withShell?: boolean; // default: true
  }
  ```
