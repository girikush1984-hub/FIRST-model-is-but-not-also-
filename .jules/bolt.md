## 2024-05-25 - Prevent Keystroke Re-renders in React Chat
**Learning:** Mapping a large array of elements inline inside a component that updates state on every keystroke (like an input field) causes (N)$ re-renders, slowing down text input.
**Action:** Extract list items into a separate component wrapped with `React.memo()` to ensure each item only re-renders when its specific props change.
