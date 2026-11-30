---
'@e2e-dev/mobile': patch
---

`device.clearAppData()` stops the pinned app and clears its data without launching it, so the next `device.openApp(app, { relaunch: true, launchArguments })` starts it fresh with the test's own launch arguments. `app.clearState()` still clears and relaunches with the target's `app.launchArguments`.
