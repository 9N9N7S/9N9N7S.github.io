# Design — BestCF

A locked design system for this app. Every page reads this file before emitting
or changing styles. Extend or amend this file when the system needs to grow.

## Genre

modern-minimal — warm, humanist, restrained. Claude-family clay accent on cream
paper; no gradients, no glassmorphism, no glow.

## Macrostructure family

- App pages: **Workbench** — stacked settings modules on warm paper, one
  transparent header rule, actions aligned to the module footer.
- Auth / status pages: **Centered Card** — single card, icon, title, one task.

Pages within a family share shape; they vary only in component archetypes.

## Theme

All colours are OKLCH in `tokens.css`. Neutrals carry the warm anchor (hue 85).

- `--color-paper`     oklch(96.6% 0.012 85)   page
- `--color-paper-2`   oklch(99% 0.005 85)     card surface
- `--color-paper-3`   oklch(94.5% 0.012 85)   inset / hover fill
- `--color-ink`       oklch(23.5% 0.008 75)   primary text
- `--color-ink-2`     oklch(49% 0.010 75)     secondary text
- `--color-ink-3`     oklch(54% 0.010 75)     helper / placeholder
- `--color-rule`      oklch(89.5% 0.008 85)   strong border
- `--color-rule-2`    oklch(93.5% 0.007 85)   hairline border
- `--color-accent`    oklch(64% 0.128 40)     brand clay (decor only)
- `--color-accent-strong` oklch(53% 0.118 40) interactive text / focus
- `--color-accent-soft`   oklch(94% 0.024 55) tinted fill
- `--color-focus`     oklch(53% 0.118 40)

Dark mode (same hue, lightness/chroma moved only):

- `--color-paper`     oklch(19% 0.008 75)
- `--color-paper-2`   oklch(24% 0.008 75)
- `--color-paper-3`   oklch(27.5% 0.009 75)
- `--color-ink`       oklch(94% 0.006 85)
- `--color-ink-2`     oklch(74% 0.008 80)
- `--color-ink-3`     oklch(63% 0.008 80)
- `--color-rule`      oklch(33% 0.008 75)
- `--color-rule-2`    oklch(29% 0.007 75)
- `--color-accent`    oklch(68% 0.12 40)
- `--color-accent-strong` oklch(72% 0.11 42)
- `--color-accent-soft`   oklch(30% 0.035 45)

Semantic: success `oklch(51% 0.075 152)` / `oklch(78% 0.08 150)` dark;
warning `oklch(54% 0.10 75)` / `oklch(78% 0.09 80)` dark;
error `oklch(51% 0.12 28)` / `oklch(74% 0.10 25)` dark.

## Typography

- Display: Inter / system sans, weight 650, roman only, tracking -0.025em.
- Body:    Inter / system sans, weight 400–550.
- Chinese: PingFang SC → HarmonyOS Sans SC → Microsoft YaHei.
- Mono:    SFMono-Regular / Consolas, weight 400.
- No serif faces anywhere. No italic headers.
- Type scale anchor: page title `clamp(22px, 2.6vw, 28px)`;
  module title 16px / 650; body 14px; helper 12–13px.

## Spacing

4-point named scale in `tokens.css`. Pages use named tokens, never raw values.
Module padding 22–24px; module gap 14px; card padding 40px.

## Motion

- Easings: `cubic-bezier(0.2, 0.7, 0.2, 1)` as `--ease-out`;
  `cubic-bezier(0.4, 0, 0.2, 1)` as `--ease-in-out`.
- Reveal: one 400ms fade + 8px rise on mount. No scroll reveals.
- Hover: colour/border only; primary buttons may lift 1px.
- Reduced motion: opacity-only, ≤150ms.

## Microinteractions stance

- Silent success. No celebratory toasts for copy/save.
- Hover delay 0ms; focus delay 0ms.
- Focus ring always visible and never animated.
- Optimistic UI unchanged; this system only touches presentation.

## CTA voice

- Primary: filled clay, 36–44px, radius 10–12px, weight 550–600, roman.
- Secondary: surface fill + 1px warm rule; hover tints toward clay.
- Danger: outlined error colour; confirmation is the only filled error button.
- No gradient fills, no glow shadows, no letter-spacing.

## Per-page allowances

- App pages MAY use data visualisation colour (latency bars, usage bars) but
  only from the semantic palette.
- Auth / status pages: typography + one icon only. No enrichment.
- Marketing content: none on this project.

## What pages MUST share

- The Claude warm paper/ink/rule ramp and the clay accent.
- Inter + CJK system sans pairing; roman display type.
- Radius ramp 8 / 10 / 14 / 16px.
- CTA voice, input voice, modal voice, focus ring.
- Header rhythm: title + right-aligned actions on a hairline rule.

## What pages MAY differ on

- Card max-width and vertical rhythm (app vs auth).
- Icon choice (lock, warning, brand).
- Data-visualisation hues within the semantic set.

## Exports

Portable tokens live in `tokens.css`. The same values are inlined into each
page's `:root` / `html.dark-mode` block because the site ships without a build
step.

### Tokens (canonical)

See `tokens.css`.

### Tailwind v4 `@theme`

```css
@theme {
  --color-paper: oklch(96.6% 0.012 85);
  --color-surface: oklch(99% 0.005 85);
  --color-ink: oklch(23.5% 0.008 75);
  --color-accent: oklch(64% 0.128 40);
  --font-sans: Inter, "PingFang SC", "Microsoft YaHei", sans-serif;
  --font-mono: "SFMono-Regular", Consolas, monospace;
  --radius-md: 10px;
  --ease-out: cubic-bezier(0.2, 0.7, 0.2, 1);
}
```

### DTCG `tokens.json`

```json
{
  "color": {
    "paper":  { "$value": "oklch(96.6% 0.012 85)", "$type": "color" },
    "ink":    { "$value": "oklch(23.5% 0.008 75)", "$type": "color" },
    "accent": { "$value": "oklch(64% 0.128 40)", "$type": "color" }
  },
  "font": {
    "sans": { "$value": "Inter", "$type": "fontFamily" },
    "mono": { "$value": "SFMono-Regular", "$type": "fontFamily" }
  },
  "space": {
    "md": { "$value": "1.5rem", "$type": "dimension" }
  }
}
```

### shadcn/ui CSS variables

```css
:root {
  --background: 96.6% 0.012 85;
  --foreground: 23.5% 0.008 75;
  --primary: 53% 0.118 40;
  --primary-foreground: 98.5% 0.006 85;
  --muted: 93.5% 0.007 85;
  --muted-foreground: 49% 0.010 75;
  --border: 89.5% 0.008 85;
  --input: 89.5% 0.008 85;
  --ring: 53% 0.118 40;
  --radius: 10px;
}
```

## Provenance

Palette derived from the Claude warm-clay family: cream paper, warm charcoal,
clay accent. Brand reference only; no third-party assets copied.
