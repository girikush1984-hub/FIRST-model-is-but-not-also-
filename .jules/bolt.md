## 2024-06-07 - AudioContext Memory Leak
**Learning:** Creating a new `AudioContext` on every text-to-speech interaction causes memory leaks and will exceed the browser limit of active AudioContexts (typically 6). This leads to silent failures or crashes in the audio pipeline.
**Action:** Implement a module-level singleton `AudioContext` in `src/services/aiService.ts` and call `resume()` on it before each playback to handle autoplay policies and reuse the context.
