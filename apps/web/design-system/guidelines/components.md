# Components

## Buttons

Primary actions use an opal or jade surface with clear text contrast, a defined hover state, pressed feedback, and a visible keyboard focus ring. Use one primary action per local decision area. Secondary actions use a porcelain or frosted surface with a semantic border. Destructive actions use `--theme-error` and require a clear label. Disabled controls use `--theme-disabled`, remain readable, and expose the native `disabled` state.

## Inputs

Inputs use a solid surface and `--theme-control-border` for field boundaries; reserve `--theme-border` for decorative borders. Provide a persistent label and concise help or error text. Focus uses `--theme-focus` and a non-color cue. Keep validation adjacent to the field and connect it with `aria-describedby`.

## Cards and modals

Cards use porcelain in day and a raised indigo surface at night. Keep borders subtle and use `--elevation-soft` for separation. Modals use `--theme-overlay`, a labelled dialog, a clear close control, and managed focus. Frosted glass is for optional framing, not the only distinction between layers.

## Navigation and feedback

Navigation marks the current destination with text or shape as well as color. Notifications announce important updates accessibly; `--theme-success`, `--theme-warning`, and `--theme-error` always accompany an icon or message. Loading controls use `--theme-loading`, expose `aria-busy`, and keep their labels understandable.
