# Warm neutral · Claude skin

A skin for the DSH Web GUI that follows Claude's design system as closely as
DSH's token and slot surfaces allow:

- **Palette** — Anthropic's anchors: Ivory `#FAF9F5` canvas, Parchment
  `#F0EEE6` rail, white cards and inputs, near-black `#141413` ink, clay
  `#D97757` as the single emphasis accent, action blue `#2A78D6` for links and
  focus, and Claude's warm charcoal `#262624` / `#30302E` duo in dark mode.
- **Type** — **Instrument Sans** (embedded variable face, latin subset, SIL
  OFL 1.1) for the interface, standing in for Styrene B; **Source Serif 4**
  (embedded variable face, 400–600, SIL OFL 1.1) for the display voice: the
  blank-state headline at 48px / semibold (42px / bold Songti in Chinese), and
  the onboarding wordmark where the brand family is consumed. Claude's product
  pairing is Copernicus for display and Styrene B for interface; this skin
  keeps that split and stays off Inter, which Anthropic's own
  frontend-design guidance names as the generic-AI tell. Chinese display copy
  falls to Songti (no negative tracking, 42px cap, bold, guarded by
  `:lang(zh)`), interface copy to PingFang. Prose gets `text-wrap: pretty`, headings
  `text-wrap: balance`, and the running clock tabular figures.
- **Motion** — Anthropic's damped grammar on a slightly softer quint curve
  (`cubic-bezier(0.22, 1, 0.36, 1)`): a long, quiet landing with a gentler
  launch than expoOut, which reads smoother on display-scale type. The theme's
  own `--ds-ease-in-out` and `--ds-transition-duration` are retimed together,
  so shipped menus, dialogs and fades soften with the skin and the dialog keeps
  the scrim's exact clock. The skin adds the transcript row entrance (6px,
  320ms), the homepage sequence (headline 560ms on a 14px rise, workspace row
  320ms at +40ms, the composer 480ms at +60ms), a menu settle (200ms,
  `scale(.99)`) and a dialog rise that reads the theme duration, the composer's
  warm focus hairline, a 120ms spring press that composes `scale` 0.96 with the
  shipped hover lift, and 200ms eased hovers. Every added animation and the
  press scale sit behind `prefers-reduced-motion: no-preference`.
- **Shape and light** — Claude's radius ladder (4 / 8 / 12 / 16 / 20 / 24px),
  soft warm hairlines, quiet shadows, a blue focus ring and a tinted text
  selection.
- **Dark mode** — the full warm charcoal palette above; Appearance keeps
  switching `light` / `dark` / `system`. The user's own bubble carries a warm
  clay tint (`#483830`, clay at ~16% over the charcoal ramp) so it separates
  from the assistant's plain-text replies at a glance; the token lands at
  1.36:1 against the `#262624` page instead of the previous 1.15:1.

The stylesheet is installed once on `document.head` from the plugin's client
half, so it covers the transcript, the Settings pages and every other main
panel — not only the conversation.

## Usage

Nothing to configure: the skin applies as soon as the bundle is active.
Refresh the page once after installing or updating it.

## Turn it off

Disable **Warm neutral** in Plugins, then refresh the page — the palette layer
and the stylesheet are disposed with the client module.

## Known limits

- Claude's real faces (Styrene, Tiempos, Copernicus, and the 2025 Anthropic
  Sans/Serif) are proprietary and are not redistributable. Instrument Sans
  stands in for Styrene B, Source Serif 4 for the Copernicus/Tiempos display
  voice, and the system mono stack for the mono face.
- The display voice targets the hero headline by its `_headline` class suffix,
  the hero phase attribute, and the brand-mark `<svg>` it contains. A DSH build
  that renames that class, drops the mark, or changes the phase attribute
  leaves the headline in Instrument Sans instead of breaking anything. The
  Chinese variant keys off `<html lang>`, which the locale plugin maintains;
  without it the headline keeps the Latin tracking.
- Motion is CSS-only and class/attribute-driven: it retimes the shipped
  animations and adds entrances at the flow-item, menu, dialog and composer
  hooks. A renamed hook drops that one detail; nothing else changes. Menus
  keep their own enter animation, so the pop is applied with `!important` on
  the entering surface only.
- The transcript entrance plays when a row mounts. When the flow's
  segmentation remounts a row that was already visible (a turn folding its
  process rows), that row replays its 200ms settle; it reads as part of the
  fold, but it is a replay rather than a new arrival.
- Component geometry follows DSH's design system; radii, spacing and control
  layout come from its tokens, not from claude.ai's DOM.

## Font licenses

`LICENSES/InstrumentSans-OFL.txt` carries the SIL Open Font License for the
embedded Instrument Sans face (`Instrument Sans` by the Instrument Sans Project
Authors).

`LICENSES/SourceSerif4-OFL.txt` carries the SIL Open Font License for the
embedded Source Serif 4 faces (`Source Serif 4` by Adobe).
