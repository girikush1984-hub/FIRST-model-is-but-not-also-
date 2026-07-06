## 2026-07-06 - AudioContext Hardware Limitation
**Learning:** Browsers have a strict hardware limitation (usually around 6 instances) for creating concurrent `AudioContext` objects. Creating a new instance on every audio playback inevitably leads to crashes or memory leaks.
**Action:** Always utilize a module-level singleton pattern for `AudioContext` and reuse it by calling `resume()` if the state becomes suspended.
