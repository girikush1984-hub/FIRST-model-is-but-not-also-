## 2024-05-24 - [AudioContext Memory Leak]
**Learning:** Browsers have a hard limit on the number of concurrent `AudioContext` instances (typically 6). Creating a new context for every audio playback in `playBase64Audio` leads to memory leaks and application crashes once this limit is reached.
**Action:** Always use a module-level singleton `AudioContext` (e.g., `sharedAudioContext`) and call `sharedAudioContext.resume()` before reusing it, as browsers suspend audio contexts that aren't immediately triggered by a user gesture.
