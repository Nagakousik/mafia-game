# Accessibility

Use semantic HTML, a logical heading hierarchy, labelled controls, and visible `:focus-visible` styling. Keep keyboard order aligned with visual order, support Escape to dismiss dismissible dialogs, and return focus to the control that opened a dialog. Never trap focus outside a modal.

Meet WCAG AA contrast for text and controls in both themes. Check actual composited colors when using transparency. Pair color with labels, icons, patterns, or shape for role, vote, error, and phase states. Respect reduced motion and do not rely on animation to convey game outcomes.

Announce phase changes and private-action results with appropriately scoped live regions. Avoid announcing timers every second; announce meaningful milestones instead. Provide accessible names for icon-only controls and maintain comfortable touch targets (at least 44 by 44 CSS pixels where practical).
