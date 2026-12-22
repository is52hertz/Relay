# Respect CursorLite's per-app placements

## Problem

CursorLite can keep single apps on their display, or return them to a chosen one, instead of moving them to the display they were summoned on. Relay still classifies such an app as `.running` when it is active on another display from the cursor, so its hotkey neither moves nor hides the window.

## Requirements

1. Read the dictionary `AppPlacements` (bundle ID to placement) from the `local.cursorlite.CursorLite` defaults domain each time a hotkey fires.
2. When the target app has an entry, skip the cursor-display check, so an active app stays `.frontmost` and runs its configured frontmost action.
3. Keep posting `cn.Teethe.Relay.foregroundSelection.v1` on launch and focus. CursorLite needs it to return an app to its chosen display.

Acceptance: Relay builds and `RelayTests` pass.
