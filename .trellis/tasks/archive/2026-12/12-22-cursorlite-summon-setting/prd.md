# Respect CursorLite's Relay summon setting

## Problem

CursorLite can turn off window summoning for Relay. While it is off, CursorLite ignores `cn.Teethe.Relay.foregroundSelection.v1`, but Relay still classifies an active app on another display as `.running`. The hotkey then neither moves nor hides the window.

## Requirements

1. Read the Boolean `SummonRelayWindows` from the `local.cursorlite.CursorLite` defaults domain each time a hotkey fires. A missing value means on, which covers older CursorLite versions.
2. When it is `false`, behave as if CursorLite is not running: keep `.frontmost` and post no notification.

Acceptance: Relay builds, `RelayTests` pass, and a change made by another process is seen without restarting Relay.
