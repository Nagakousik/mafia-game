# Mafia Night Design System V1.0

## Design identity

Mafia Night is a tactile indie-realism interface for a crystal-enchanted alpine village. Monument Valley-like geometry and Sky-like lighting inform calm silhouettes and atmospheric depth. Day is soft ivory, jade, and aqua with warm ambient light. Night is periwinkle and deep indigo with subtle crystal glow. Porcelain, frosted glass, and crystal are material references; the opal treatment is reserved for primary actions. Private roles use distinct, subtle auras.

The system favors readable, accessible controls, responsive layouts, and gentle motion. It avoids harsh black, excessive neon, and generic SaaS styling.

## Structure

```text
design-system/
  tokens/       Canonical CSS custom properties and Tailwind theme mappings
  guidelines/   Component, interaction, game, responsive, and accessibility rules
  README.md
  CHANGELOG.md
```

`tokens/index.css` is the single import entry. Individual token files own one category; semantic theme values are defined in `themes.css` and role values in `roles.css`.

## Token use

Global styles import the token entry after Tailwind. Use semantic tokens in CSS:

```css
.game-panel {
  color: var(--theme-text);
  background: var(--theme-surface);
  border: 1px solid var(--theme-border);
  border-radius: var(--shape-radius-lg);
  box-shadow: var(--elevation-soft);
}
```

Tailwind utilities are available for mapped semantic colors and typography, such as `bg-surface`, `text-text`, `text-text-muted`, `font-display`, and `font-sans`. For CSS, use the underlying custom properties. Do not introduce a second copy of a token value in component styles.

## Theme use

Day is the default. Set `data-theme="night"` on the root element or a themed game region to select night tokens; use `data-theme="day"` to explicitly select day. Components consume semantic variables and should not branch on palette values. Ensure both themes preserve contrast.

## Future UI work

Read this file and the relevant guideline before building UI. Use the existing tokens and patterns, use semantic HTML, and support responsive layouts, keyboard input, focus visibility, and reduced motion. Do not hardcode one-off UI colors, typography, radii, shadows, or timing. When a reusable pattern is introduced, document it in the guidelines and add a token only when it represents a system-wide value. Keep game screens separate from foundation token definitions.
