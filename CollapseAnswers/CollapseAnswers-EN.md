# Collapse AI Answers

*Languages: **English** · [中文](CollapseAnswers-ZH) · [日本語](CollapseAnswers-JA)*

## 1. What is this feature?
In long conversations, AI responses can take up a lot of screen space, forcing you to scroll endlessly to find what you need.

**"Collapse AI Answers"** lets you fold all AI responses in the current conversation into compact previews with a single click, making it easy to scan through long conversations without being overwhelmed by walls of text.

- **One-Click Batch Fold**: Click the footer button to instantly collapse all AI responses in the current conversation into 2–4 line previews.
- **Per-Answer Toggle**: After folding, click any collapsed response to expand it; click the top area of an expanded response to collapse it again.
- **Per-Conversation Scope**: Switching to another chat resets everything — no stale state.

## 2. How to Use

1. Click the **"Fold AI replies"** button in the AI Chat Folders panel footer.
2. All AI responses in the current conversation collapse into compact previews, with a **"Click to show detail"** hint in the top-right corner.
3. **Expand a response**: Click on the collapsed content area.
4. **Collapse a response**: Click the top area (about 40px) of an expanded response.
5. **Reset all**: Switch to another conversation or refresh the page — all responses return to their expanded state.

## 3. Collapse Appearance
| Platform | Preview Lines | Collapse Method |
| :--- | :--- | :--- |
| Gemini | ~2 lines | Line-clamp truncation |
| ChatGPT | ~4 lines | Height limit + overflow hidden |
| Claude | ~4 lines | Height limit + overflow hidden |

Collapsed responses display a **"Click to show detail"** hint, making it easy to identify expandable content.

## 4. Supported Platforms
| Platform | Supported |
| :--- | :--- |
| ChatGPT | ✅ |
| Gemini | ✅ |
| Claude | ✅ |
| DeepSeek | ❌ Not supported |

> **Why DeepSeek is not supported**: DeepSeek uses a virtual list that removes off-screen DOM nodes during scrolling, causing the collapse anchor to be lost and making the feature unreliable.

## 5. Notes
- Collapse state is **not persisted** — switching conversations or refreshing the page restores all responses to their expanded state. This is intentional, to avoid confusing saved states.
- Collapsing **does not modify your original conversation content** — it only changes how it is displayed.
- On platforms with infinite scroll (Gemini, ChatGPT), older responses loaded during scrolling are automatically collapsed without needing to click the button again.
- If you continue chatting with the AI after folding, **new responses are not automatically collapsed** — they remain expanded for easy reading.

## See also
- [`docs/features/CollapseAnswers.md`](https://github.com/huangzf128/AIChatFolders/blob/main/docs/features/CollapseAnswers.md) — the technical design doc this page is based on.