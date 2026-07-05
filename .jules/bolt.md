## 2024-05-01 - AudioContext Memory Leaks
**Learning:** Browsers have a strict hardware limit on the number of concurrent `AudioContext` objects that can be created (usually 6). Creating a new context for every piece of generated speech without properly closing the old ones quickly exhausts memory and causes a fatal crash.
**Action:** When handling programmatic audio generation, always implement `AudioContext` as a module-level singleton and ensure to call `audioContext.resume()` before use, as browsers suspend contexts created before user interaction.
