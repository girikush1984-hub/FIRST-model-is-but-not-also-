## 2024-05-24 - [AudioContext Limitation]
**Learning:** Browsers have a hard limit (usually 6) on the number of active `AudioContext` instances per tab. Creating a new `AudioContext` for every audio playback in `src/services/aiService.ts` quickly exhausts this limit and causes memory leaks over long sessions.
**Action:** Always maintain `AudioContext` as a module-level singleton and resume it (`audioContext.resume()`) before reuse, to prevent crashes and save memory.
