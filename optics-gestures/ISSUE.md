<!-- Open with the feature request template: https://github.com/mozarkai/optics-framework/issues/new?template=feature_request.yml -->

# Title
feat: Long Press Element, Drag Element and Pinch Element keywords

## Problem
Optics can press, swipe and scroll, but it can't do gestures that start and end on elements. A test can't:
- long-press a message to open its context menu,
- drag a card onto a column or reorder a list,
- pinch to zoom a map, photo or chart.

Roadmap: "Drag, long press and pinch" (Reach every part of the app, High priority).

## Proposal
- Add one driver primitive, `DriverInterface.touch_gesture(paths, hold_ms, move_ms)`. Each path is one finger. Long press, drag and pinch all use it.
- Add three keywords, all located through the existing strategy ladder (XPath → text → OCR → image, with AOI, retries and self-heal):
  - `Long Press Element <element> [duration]`
  - `Drag Element <element> <target> [hold] [duration]`
  - `Pinch Element <element> [scale] [spread] [duration]`
- Appium (Android/iOS): multi-finger W3C actions. Playwright (desktop browsers): one mouse pointer. Any other driver refuses with E0105, and the MCP server only offers the keywords where they work.
