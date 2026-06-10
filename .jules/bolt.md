## 2024-03-24 - [AudioContext Memory Leak]
**Learning:** Creating a new `AudioContext` instance for every audio playback quickly hits browser limits (typically around 6 instances) and causes severe memory leaks. The context objects are not automatically garbage collected.
**Action:** Maintain a module-level singleton `AudioContext` (e.g., `sharedAudioContext`). Initialize it once, and always call `sharedAudioContext.resume()` before playing audio, as browsers may auto-suspend inactive contexts.
