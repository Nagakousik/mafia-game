# Game UI patterns

## Lobby and players

Show room status, player count, readiness, and host actions as clearly labelled information. Player cards use the same surface and spacing tokens, with distinct accessible labels for host, ready, disconnected, or eliminated states. Never expose a private role before the game permits it.

## Role reveal and night actions

Role reveals use a restrained role-specific aura from `tokens/roles.css`, a 550ms hold, and a clearly readable role name and instruction. Render role names with `--theme-text`; role colors and auras are accents, not the only label or meaning. Do not reveal private role information in shared announcements, document titles, or accessible text visible to other players. Night actions state the target, consequence, and confirmation status before submission.

## Voting and phases

Voting identifies the selected target and whether a vote is pending, submitted, or locked. Show totals only when game rules allow them. Phase indicators use both text and a visual marker; day/night transitions use the 700ms phase token and reduced-motion behavior.

## Notifications and results

Announce meaningful events without overwhelming the player. Results distinguish public outcomes from private information and use text and semantic icons in addition to color. Keep final outcomes readable at mobile widths.
