# Treat Active App on Another Display as Summonable When CursorLite Runs

## Background & Problem

In a dual-display setup with CursorLite running, moving the mouse cursor to Display B with the same trackpad/mouse does not change `NSWorkspace.shared.frontmostApplication` in macOS. If the target app's active window is still on Display A and the user presses that app's Relay hotkey while looking at Display B:

- Previously, `AppActivationService.runtimeState(for:)` saw `frontBundleID == app.bundleIdentifier` and classified the app as `.frontmost`, triggering the frontmost toggle action (e.g., `hide` or `minimize`) on Display A instead of summoning the window onto Display B.
- Meanwhile, if the user happened to click anywhere on Display B first, pressing the same hotkey classified the app as `.running` and summoned it to Display B.

## Requirements

1. **Cursor-display presence check (CursorLite companion active only)**:
   - When `local.cursorlite.CursorLite` is running and at least two non-mirrored active displays exist, an active target app (`frontBundleID == app.bundleIdentifier`) whose frontmost visible window is on a different display from the current mouse cursor is classified as `.running` instead of `.frontmost`.
   - Pressing the hotkey the first time therefore resolves to the background focus path (`perform(.focus)` -> posts `cn.Teethe.Relay.foregroundSelection.v1` + `bringToFront`), allowing CursorLite to move the window onto the cursor's display.
   - Pressing the hotkey a second time (once the window is on the cursor's display) classifies it as `.frontmost` and performs the configured frontmost action (hide / minimize / returnToPrevious / cycle).
2. **Fail-safe & zero permission prompts**:
   - When `local.cursorlite.CursorLite` is **not** running, single-display/mirrored mode is active, or cursor/window geometry cannot be determined, preserve `.frontmost` unchanged so Relay hotkeys never become no-ops without CursorLite.
   - Never trigger an Accessibility permission prompt. Read focused window bounds through `WindowMinimizer` only when `minimizer.isTrusted` is already true, falling back to public `CGWindowListCopyWindowInfo([.optionOnScreenOnly, .excludeDesktopElements], kCGNullWindowID)` bounds.
3. **Pure geometry unit tests**:
   - Keep multi-display presence geometry pure and nonisolated in `AppActivationDecision.isOnAnotherDisplay(windowFrame:cursorLocation:displayBounds:)` and cover same-display, cross-display, single-display, overhang overlap, and out-of-bounds fail-safe cases in `RelayTests`.
