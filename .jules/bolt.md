## 2024-05-24 - [AudioContext Memory Leak]
**Learning:** Creating a new `AudioContext` on every function call leads to memory leaks and eventually hitting the browser's hardware limit for concurrent audio contexts.
**Action:** Use a module-level singleton `AudioContext` and resume it upon reuse (`audioContext.resume()`) to prevent these issues.