## 2024-05-24 - Typing causes full list re-render
**Learning:** Found a performance bottleneck specific to this codebase's architecture where `App.tsx` has typing (frequent state updates `inputText`) coupled with a potentially large message list, causing unnecessary re-renders.
**Action:** Use `useMemo` to memoize the rendered message list based on the `messages` array, preventing re-renders on every keystroke.
