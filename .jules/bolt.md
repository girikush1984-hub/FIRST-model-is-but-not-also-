## 2024-05-24 - AudioContext Memory Leak Anti-Pattern
**Learning:** Creating a new `AudioContext` on every interaction (e.g., in a TTS playback function) leads to severe memory leaks and eventually crashes the browser because browsers enforce a strict limit on maximum concurrent hardware audio contexts (usually around 6).
**Action:** Always maintain `AudioContext` as a module-level singleton and reuse it. Call `audioContext.resume()` before playing if it entered a suspended state.
