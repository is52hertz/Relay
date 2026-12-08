# Foreground app selection for CursorLite

Relay should tell a running CursorLite instance which app the user explicitly asked to launch or focus. The receiving utility owns all display selection, window movement, feedback and undo.

Post one current-session distributed notification from the launch/focus decision branch before requesting activation. Include the intended bundle identifier and monotonic timestamp. Do not send coordinates, window contents or hotkey values. Preserve Relay's hide, minimize, cycle, return, background-launch and show-without-focus behavior. No new permissions or storage.

Acceptance: build Relay locally, run its unit tests, verify the selection and exclusion cases, and check the notification contract against CursorLite. No release or push.
