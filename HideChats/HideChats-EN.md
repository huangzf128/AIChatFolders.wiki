# Hide Categorized Chats

*Languages: **English** · [中文](HideChats-ZH) · [日本語](HideChats-JA)*

## 1. What is this feature?
After you save a conversation to a folder, it appears in **both** the AI platform's native history list **and** the AI Chat Folders sidebar — meaning the same chat shows up twice.

**"Hide Categorized Chats"** lets you hide already-organized conversations from the native list with a single click, keeping your daily chat list clean while accessing saved chats through the extension panel.

- **One-Click Toggle**: Use the eye icon 👁 in the panel footer to switch between showing and hiding.
- **Disabled by Default**: No chats are hidden until you explicitly enable it.

## 2. How to Use

1. Click the **👁 eye icon** in the AI Chat Folders panel footer.
2. The icon changes to 👁‍🗨 (eye with slash), indicating hide mode is active — categorized chats disappear from the native list.
3. Click the icon again to restore all chats in the native list.

## 3. Automatic Behavior
When hide mode is active, the extension automatically handles the following:

| Action | Result |
| :--- | :--- |
| Save a chat to a folder | The chat is **immediately hidden** from the native list |
| Remove a chat from a folder | The chat is **immediately shown** again in the native list |
| Delete an entire folder | All chats from that folder are **immediately shown** again |
| Platform loads more chats (infinite scroll) | Newly loaded categorized chats are **automatically hidden** |

## 4. Supported Platforms
| Platform | Supported |
| :--- | :--- |
| ChatGPT | ✅ |
| Gemini | ✅ |
| Claude | ✅ |
| DeepSeek | ✅ |

## 5. Notes
- Hiding only affects **visibility in the native list** — no conversations are deleted or modified.
- Your hide/show preference is saved automatically and persists across page refreshes.
- Disabling hide mode instantly restores all hidden chats in the native list.

## See also
- [`docs/features/HideChats.md`](https://github.com/huangzf128/AIChatFolders/blob/main/docs/features/HideChats.md) — the technical design doc this page is based on.