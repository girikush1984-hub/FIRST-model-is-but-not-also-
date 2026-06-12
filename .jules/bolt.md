## 2024-05-15 - AudioContext Browser Limit
**Learning:** Browsers have a hardware limit on the number of concurrent `AudioContext` instances that can be created. Continuously creating new instances on each audio playback (e.g., in chat responses) leads to memory leaks and eventually playback failure once the limit is reached.
**Action:** Always maintain `AudioContext` as a module-level singleton and reuse it. Call `resume()` before playback in case the browser suspended it.
