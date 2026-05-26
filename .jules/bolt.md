
## 2024-05-18 - [Top-level state causing full list re-renders]
**Learning:** Found a performance bottleneck where `inputText` state was kept in the top-level `App` component along with a long chat history mapped dynamically. This caused the entire application, including the O(N) message list, to re-render on every keystroke, leading to input lag.
**Action:** Always wrap large rendered list items in `React.memo` or extract input components so state updates do not trigger unnecessary re-renders of large lists.
