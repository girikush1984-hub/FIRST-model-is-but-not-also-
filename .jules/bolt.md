## 2026-06-19 - [AudioContext Memory Leak Prevention]
**Learning:** Instantiating a new `AudioContext` for every audio playback can lead to memory leaks and eventually exceed browser limits (typically around 6 concurrent hardware contexts).
**Action:** Use a single, shared `AudioContext` singleton at the module level. Resume the context (`audioContext.resume()`) before playback as it may suspend when idle or before user interaction.
