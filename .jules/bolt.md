## 2024-10-24 - AudioContext Memory Leaks
**Learning:** Creating a new `AudioContext` on every audio playback (e.g., in `playBase64Audio`) can cause severe memory leaks and exceed browser hardware context limits, eventually crashing the application or stopping audio playback.
**Action:** Always use a module-level singleton for `AudioContext` and call `resume()` on it before use to comply with browser autoplay policies and recycle the existing context.
