## 2024-06-25 - Prevent AudioContext Memory Leaks & Limit Exhaustion
**Learning:** Browsers enforce a strict limit on the number of concurrent `AudioContext` instances per page (usually 6). Creating a new instance on every audio playback quickly crashes audio functionality.
**Action:** Always implement `AudioContext` as a module-level singleton and explicitly resume it (`audioContext.resume()`) before use to comply with browser autoplay policies.
