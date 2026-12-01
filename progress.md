# Timeline: progress

## START HERE
Last updated 2026-10-16. Read order: `CLAUDE.md` (what the app is, file map, traps), then this file. There is no `chat.md` yet.

## Goal right now
Maintenance only. The app is published and working; no feature work is planned.

## Status
| Area | State |
|---|---|
| App (`index.html`) | Live at https://timothyhadfield.github.io/timeline/ |
| Tests | `tests/page.test.mjs` |
| 2026-12-01 audit | Touch drag and pinch; sharp canvas; compact phone layout; + / − zoom around the middle; year labels never crowd; deep zoom on long ranges is quick; zoomed out, the biggest event stays; deleting an event or switching timeline ends an edit; significance 0 is refused; unreadable saved data is kept in `timelineAppData_unreadable` |
| Repo | Public, published 2026-09-27 with README and screenshots |
| 2026-10-16 sweep | 7 logic bugs fixed (see Decisions); CLAUDE.md and this file added |
| 2026-10-17 site icon | `icon.svg` (tab) + `apple-touch-icon.png` 180px (iPhone home screen): a timeline bar with three event pins of different sizes on navy |

## Authorized next steps
None.

## Standing instructions
- None specific to this project yet (global rules apply).

## Traps
- See `CLAUDE.md` Traps (local dates, DST-safe day stepping, `edgePadding()` in all x math).
- No accounts, so no `claude-test` account is needed.

## Decisions
- 2026-10-17 fix: buttons/inputs no longer fall back to a serif font in Safari (`font-family: inherit` on form controls); the two browser `confirm()` popups (delete event, delete timeline) are now an in-page dialog (`appConfirm`, reusing the edit modal's overlay/box; OK/Enter deletes, Cancel/Escape/backdrop doesn't).
- 2026-10-16 sweep: biggest events now win overlaps (Apollo 11, significance 20, was hidden behind smaller events); event dots line up with their day ticks (they were drawn at UTC midnight, 6-7 h early); years below 100 no longer show as 19xx; day ticks no longer repeat or skip around daylight-saving changes or month ends; wheel zoom no longer drifts off the mouse; hovering the zoom buttons no longer pans the view, and leaving the window from an edge stops edge scrolling; on phones the help box no longer sits under the zoom buttons.

## NOT verified
- Real iPhone (only WebKit at 393 px via phone-view). The pinch is tested with synthetic pointer events only.

## Rejected / parked
- Nothing yet.
