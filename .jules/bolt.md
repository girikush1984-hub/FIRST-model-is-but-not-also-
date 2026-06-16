## 2024-10-24 - [AudioContext Memory Leaks & Limits]
**Learning:** Instantiating a new `AudioContext` for every playback without explicitly closing it can rapidly consume memory and exceed browser limits on the number of concurrent contexts, potentially leading to application failure or severe performance degradation.
**Action:** Always maintain `AudioContext` as a module-level singleton and invoke `audioContext.resume()` upon reuse.
