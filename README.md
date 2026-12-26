# 柿子椒熊 · Quokka Desktop Pet 🐹

一只陪伴学习与编程的棕色短尾矮袋鼠。工作时，它会认真敲击键盘！

A little quokka companion that types while you work.

![工作动画 / Typing animation](running.gif)

## 下载 / Download

- [完整透明 PNG 动画精灵图 / Full sprite sheet](keyboard-atlas.png)
- [全部状态动画预览 / All states preview](all-states.gif)
- [工作动画六帧 / Six typing frames](typing-preview.png)

在 GitHub 页面点击 **Code → Download ZIP** 可一次性下载全部素材。

## 精灵图规格 / Sprite specification

PNG RGBA, 1536 × 2288 px, 8 columns × 11 rows, cell size 192 × 208 px. Each animation occupies the leftmost cells of its row; unused cells are transparent.

| Row (0-indexed) | State | Frames |
| --- | --- | ---: |
| 0 | idle | 6 + optional neutral |
| 1 | running-right | 8 |
| 2 | running-left | 8 |
| 3 | waving | 4 |
| 4 | jumping | 5 |
| 5 | failed | 8 |
| 6 | waiting | 6 |
| 7 | running (working/typing) | 6 |
| 8 | review | 6 |
| 9 | look clockwise 0°–157.5° | 8 |
| 10 | look clockwise 180°–337.5° | 8 |

View direction uses screen coordinates: 0° up, 90° right, 180° down, 270° left. Each look frame advances by 22.5°.

## 使用 / Usage

The sprite sheet was validated in ChatGPT Work's v2 pet format. If your pet-enabled client supports importing custom sprite sheets, choose the PNG above. For other agents or independent desktop overlays, use the row/frame coordinates to implement an animation renderer. This repository is an artwork asset pack, not a standalone executable or a verified native plug-in for third-party agents.

AI-assisted artwork created with OpenAI image generation.

