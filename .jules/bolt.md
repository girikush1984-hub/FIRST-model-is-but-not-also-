## 2024-06-05 - Optimize AudioContext usage
**Learning:** Creating a new AudioContext per message in a long-running chat session leads to memory leaks and hits the browser's strict active context limit (~6), crashing playback.
**Action:** Maintain AudioContext as a module-level singleton and call `resume()` upon reuse to ensure continuous playback without exceeding browser limits.
