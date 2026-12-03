# Title
feat(keywords): long press, drag and pinch gestures on elements

## What
- `DriverInterface.touch_gesture(paths, hold_ms, move_ms)`: one primitive for multi-finger touch. Each path is one finger. Every finger goes down at its first point, holds, moves through the rest of its path together with the others, then lifts. `DriverInterface.element_center(element)` gives where a finger touches an element handle. Drivers that don't override either method refuse with E0105.
- Appium (Android, iOS): `touch_gesture` sends one W3C action with a touch pointer per finger, so a pinch's two fingers move together. `element_center` uses `element.rect`.
- Playwright (desktop browsers): `touch_gesture` drives one finger with the mouse (down, hold, stepped moves, up). It refuses two fingers and phone profiles with E0105, because Playwright's touchscreen can only tap.
- New `ActionKeyword` keywords, each going through `_locate_and_act`, so they get the strategy ladder, AOI, retries, popup rules and self-heal:
  - `Long Press Element <element> [duration=1000]`
  - `Drag Element <element> <target> [hold=500] [duration=1000]`: locates the target first, then drags the element onto it.
  - `Pinch Element <element> [scale=0.5] [spread=200] [duration=500]`: two fingers level with the element's centre. A scale below 1 pinches in; above 1 spreads out.
- `Optics` SDK and Robot wrappers for all three, so `optics generate` and Robot users can call them.
- `_act_on` now raises E0105 straight away, as it already does E0405 and E0106. When the driver can't do the action, trying the next strategy's result can't help.

## Why
Roadmap: "Drag, long press and pinch". Optics could press, swipe and scroll, but not gestures that start and end on elements: context menus, drag-and-drop boards, reorderable lists, zoomable maps and images.

Fixes #<ISSUE_NUMBER>

## Non-obvious choices
- **One primitive instead of three driver methods.** A new driver implements `touch_gesture` once and gets all three keywords. Each finger has the same number of actions (move, down, pause, moves, up) because W3C actions run tick by tick across input sources. That keeps the fingers in step.
- **The keywords call `self.driver.touch_gesture` directly.** `agent_core.runs_on` reads the driver calls in a keyword's source, so the MCP server hides these keywords on drivers that don't support gestures (Selenium, BLE), with no extra wiring.
- **`Drag Element` has a `hold` param.** Android drag-and-drop and most reorderable lists only start a drag after a long press. A plain swipe would scroll them instead.
- **Appium `touch_gesture` is `@supported_on(*MOBILE)`.** On desktop sessions a "touch" pointer means nothing.

## Validation
- `tests/integration/test_playwright_journey.py`: a real-Chromium journey through `run_project` presses (Tapped), long-presses (Held long) and drags a card onto a column (Card moved to Done) on a new `gestures.html` fixture. Two table rows check that a pinch, and a gesture on a phone profile, fail the step with Playwright's reason after one try.
- `tests/units/engines/drivers/test_appium_touch_gesture.py`: the exact W3C payload the Appium server gets for a long press, a drag and a two-finger pinch, and that a desktop session refuses with E0105 without sending anything.
- `poetry run pre-commit run` passes on every changed file (ruff, bandit, layers, sonar-lint, check_tests).
- Full `poetry run pytest` passes, apart from `test_selenium_journey.py`, which fails identically on untouched `main` in my environment (ChromeDriver/Chrome version mismatch).
- `CLAUDE.md` line anchors updated for the shifted symbols (`test_claude_md_anchors` passes).

## Follow-ups
- Selenium `touch_gesture` (mouse pointer through `ActionBuilder`).
- Multi-finger touch in Playwright Chromium over CDP `Input.dispatchTouchEvent`.
- Add `long_press_element` to `_heal_dispatch` and `HEAL_GUIDE`, so self-heal can choose it.
- Keyword docs pages in `optics-framework-org`.
