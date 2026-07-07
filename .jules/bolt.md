## 2024-07-07 - AudioContext Browser Limits
**Learning:** Browsers typically limit the number of active `AudioContext` instances (often around 6). Creating a new context for every audio playback causes the application to hit this limit, resulting in silence or crashes after a few messages.
**Action:** Always maintain `AudioContext` as a module-level singleton and resume it (`audioContext.resume()`) before reuse, as browsers may suspend it due to lack of recent interaction.
