## 2025-03-08 - [Memory Leak] AudioContext Limitations
**Learning:** Browsers have a strict hardware limit on the number of concurrent `AudioContext` instances a page can hold (often capped at ~6). Creating a new context on every audio playback causes memory leaks and will eventually crash the application's audio capabilities once the limit is reached.
**Action:** Use a module-level singleton (`sharedAudioContext`) to share a single instance across playbacks, and remember to resume it (`sharedAudioContext.resume()`) if it falls into a suspended state.
