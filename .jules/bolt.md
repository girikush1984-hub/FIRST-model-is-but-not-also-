## 2024-05-24 - Efficient Base64 to Float32Array Audio Conversion
**Learning:** In Javascript, converting a Base64 string directly to an Int16Array via its underlying Uint8Array buffer and then scaling to Float32 is slightly faster than scaling and assigning directly from the DataView `getInt16`. The browser handles TypedArray conversions internally very well.
**Action:** Use typed arrays mapping over the buffer directly instead of `DataView.getInt16` where possible, especially for real-time audio playback buffering.
