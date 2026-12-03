# How to submit the gestures PR to mozarkai/optics-framework

The patch was made against upstream commit `310fa0ebcc626d0bf09233b4120e7a273d025dd5`.

1. Star the repo, then fork it on GitHub: https://github.com/mozarkai/optics-framework
2. Open the issue with `ISSUE.md`, using the feature request template:
   https://github.com/mozarkai/optics-framework/issues/new?template=feature_request.yml
   Write down its number.
3. On your machine:
   ```bash
   git clone https://github.com/<you>/optics-framework && cd optics-framework
   git checkout -b feat/element-gestures
   git apply /path/to/gestures.patch        # if upstream moved on: git apply -3 gestures.patch
   poetry install --with dev,test -E appium -E playwright
   poetry run pre-commit install
   poetry run pytest tests/units/engines/drivers/test_appium_touch_gesture.py \
       tests/integration/test_playwright_journey.py -k "gesture or long_presses"
   ```
4. Split it into logical commits, as their CLAUDE.md asks (Conventional Commits, no AI co-author lines):
   ```bash
   git add optics_framework/common/driver_interface.py optics_framework/engines/drivers/ tests/units/engines/drivers/test_appium_touch_gesture.py
   git commit -m "feat(drivers): touch_gesture primitive for Appium and Playwright"
   git add -A
   git commit -m "feat(keywords): Long Press Element, Drag Element and Pinch Element"
   git push -u origin feat/element-gestures
   ```
5. Open the PR against `mozarkai/optics-framework` main. Paste `PR.md` as the body and replace `#<ISSUE_NUMBER>`.

## Be ready to explain in the interview
- Why one `touch_gesture(paths, hold_ms, move_ms)` primitive instead of one driver method per gesture.
- Why every W3C finger gets the same number of actions (the ticks line up, so the fingers move together).
- Why E0105 now stops the strategy ladder in `_act_on`.
- How `runs_on` hides the keywords from MCP on drivers that can't do them.
- Why `Drag Element` holds first (Android drag-and-drop and reorderable lists need a long press).
