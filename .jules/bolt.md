## 2024-05-24 - [React Component Re-renders on Keystroke]
**Learning:** Inchat applications built with React, uncontrolled components or top-level state updates for input (like `inputText` triggering App re-renders) causes the entire `messages.map` list to re-render on every single keystroke. This causes massive O(N) re-renders, stalling the UI when history grows.
**Action:** Always wrap individual list item components (like chat messages) in `React.memo()` when the parent component manages rapidly changing state (like input fields). This reduces renders from O(N) to O(1) per keystroke.
