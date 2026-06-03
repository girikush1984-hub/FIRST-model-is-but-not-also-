## 2024-06-03 - AudioContext Instantiation Anti-Pattern
**Learning:** Re-instantiating `AudioContext` on every play call rather than using a singleton creates memory leaks and adds significant overhead for the browser. Browsers also limit the total number of audio contexts that can be created.
**Action:** Always instantiate `AudioContext` once as a singleton or module-level variable and reuse it. Ensure `audioContext.resume()` is called on reuse to handle autoplay policies.
