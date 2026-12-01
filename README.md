<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/branding/banner-dark.svg">
  <img alt="Langly — Your screen. Your language." src="assets/branding/banner-light.svg" width="760">
</picture>

<br>

![Status: Planning](https://img.shields.io/badge/status-planning-5829D8?style=flat-square)
![Target: Windows](https://img.shields.io/badge/target-Windows-171420?style=flat-square)
![Planned: x64 and ARM64](https://img.shields.io/badge/planned-x64%20%7C%20ARM64-5829D8?style=flat-square)

[About](#about) · [Features](#planned-features) · [Roadmap](#roadmap) · [Issues](https://github.com/JNathan34/Langly-Translate/issues)

</div>

---

## About

Langly is a planned Windows utility that translates text directly on your screen. Rather than copying text into a translator, select your preferred language and let Langly display translated text over the original application.

The goal is to make foreign-language applications, websites and games easier to use without changing their underlying content or interrupting normal interaction.

> **Development status:** Langly is currently in the planning stage. There is no working build or installer yet.

## Planned features

| Feature | Description |
| :--- | :--- |
| Live screen translation | Detect and translate text as content changes. |
| Language detection | Recognise the original language automatically. |
| Native-style overlay | Display translations close to their original positions while keeping the underlying app interactive. |
| Selective translation | Translate an entire display, a specific window or a selected region. |
| Offline and online engines | Evaluate local translation models and optional cloud providers. |
| Quick controls | Pause, resume or reveal original text with a shortcut. |
| Efficient processing | Cache translations and avoid unnecessary OCR on unchanged content. |
| Windows compatibility | Target native x64 and ARM64 builds, with multi-monitor and DPI support. |

## How it will work

```mermaid
flowchart LR
    A[Screen capture] --> B[Text recognition]
    B --> C[Language detection]
    C --> D[Translation]
    D --> E[Text overlay]
    D <--> F[Translation cache]
```

Langly will capture the selected screen area, identify text and its position, translate it, then draw the result in a click-through overlay. The underlying application remains unchanged.

## Roadmap

Development is tracked in [GitHub Issues](https://github.com/JNathan34/Langly-Translate/issues).

| Phase | Planned work |
| :--- | :--- |
| 01 · Foundation | [Windows app shell and settings](https://github.com/JNathan34/Langly-Translate/issues/1) |
| 02 · Recognition | [Screen capture and OCR](https://github.com/JNathan34/Langly-Translate/issues/2) |
| 03 · Translation | [Translation providers and cache](https://github.com/JNathan34/Langly-Translate/issues/3) |
| 04 · Overlay | [Click-through translated text](https://github.com/JNathan34/Langly-Translate/issues/4) |
| 05 · Live mode | [Live translation and capture modes](https://github.com/JNathan34/Langly-Translate/issues/5) |
| 06 · Privacy | [Privacy and performance safeguards](https://github.com/JNathan34/Langly-Translate/issues/6) |
| 07 · Preview | [Windows packaging and testing](https://github.com/JNathan34/Langly-Translate/issues/7) |

## Technical direction

The proposed architecture uses C#/.NET, WinUI 3, Windows Graphics Capture, an OCR engine and interchangeable translation providers. These are starting points, not committed dependencies. See [the design notes](docs/architecture.md) for the proposed approach and limitations.

## Privacy

Screen capture can contain private information. The intended design keeps capture and recognition local, avoids persistent screenshot storage, and requires explicit consent for online translation. Protected or restricted content may not be capturable.

## Downloads

No release is available yet. Future builds will be published under [Releases](https://github.com/JNathan34/Langly-Translate/releases).

---

<div align="center">
  <img src="assets/branding/icon.svg" width="36" alt="Langly icon"><br>
  <sub><strong>Langly</strong> · Your screen. Your language.</sub>
</div>
