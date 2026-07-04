## 2024-05-24 - AudioContext Memory Leak
**Learning:** Instantiating `AudioContext` repeatedly per request without closing it can cause memory leaks and exceed the browser's maximum hardware audio context limit. Browsers enforce a strict limit on the number of concurrent audio contexts (usually around 6).
**Action:** Always maintain `AudioContext` as a module-level singleton and reuse it. Make sure to call `audioContext.resume()` upon reuse, as browsers may suspend the context to save resources.
