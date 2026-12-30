# Interactions

Interactive controls provide hover, active, focus-visible, disabled, loading, and error behavior where applicable. Hover is an enhancement; all actions must work by keyboard, touch, and pointer. Provide immediate pressed feedback without changing layout. Do not communicate state through color alone.

Use `--duration-fast` for small control feedback, `--duration-standard` for ordinary state changes, and `--duration-phase` (700ms) for day/night transitions. Role reveal holds for 550ms with `--duration-role-reveal`, then presents the role and action clearly. Keep transition easing consistent with the motion tokens.

Respect `prefers-reduced-motion`. Avoid flashing, repeated pulsing, parallax, or motion that delays access to an action. Reduced motion shortens token-based timing; any CSS animation outside tokens must also have a reduced-motion rule.
