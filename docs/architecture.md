# Langly — technical design notes

> Proposed architecture. No implementation has been verified yet.

## Pipeline

1. Capture a user-selected display, window or region through Windows Graphics Capture.
2. Detect changed regions and run OCR only where useful.
3. Group recognised words into meaningful lines or blocks, preserving bounding boxes and language confidence.
4. Translate through a provider interface, using bounded in-memory caching and cancellation.
5. Map positions through DPI-aware coordinates and render the translated blocks in a non-interactive overlay.

## Candidate technologies

| Area | Candidate |
|---|---|
| Desktop shell | C#/.NET, WinUI 3 |
| Capture | Windows Graphics Capture |
| OCR | Windows OCR; benchmark alternatives |
| Local translation | ONNX-compatible models, subject to testing and model licences |
| Online translation | Optional provider APIs |
| Rendering | Transparent click-through window, with DPI-aware positioning |
| Distribution | Native Windows x64 and ARM64 packages |

## Design constraints

- Never claim support for protected content or secure desktops.
- Exclude the overlay from screen capture where possible to avoid feedback loops.
- Provide a pause control, original-text view, application exclusions and online-provider consent.
- Avoid retaining raw screenshots or sensitive text on disk by default.
- Evaluate latency, OCR quality, layout fit, memory usage and battery impact on both target architectures.
- Keep the first release focused on static application text and region translation before expanding to games and fast-moving content.

Track implementation in [GitHub Issues](https://github.com/JNathan34/Langly-Translate/issues).
