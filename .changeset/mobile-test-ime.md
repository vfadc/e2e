---
'@e2e-dev/mobile': patch
---

`mobile({ platform: 'android', testIme: false })` keeps the emulator's own keyboard instead of agent-device's headless test IME, for apps whose layout or controls depend on the keyboard being open. Every open the engine sends carries it. Omitted, agent-device's default is unchanged; set on iOS, it is `INVALID_CONFIG`.
