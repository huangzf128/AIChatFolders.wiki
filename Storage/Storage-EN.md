# Data Storage Overview

*Languages: **English** · [中文](Storage-ZH) · [日本語](Storage-JA)*

## 1. Privacy & Security Principles
- **Zero Chat Content Stored**: AI Chat Folders NEVER saves, reads, or uploads your actual conversation content. The extension only manages metadata essential for organization (e.g., folder names, colors, structure, chat IDs, and title links).
- **Browser Local / Official Sync Only**: The extension operates without custom external servers. All data is stored in JSON format via your browser's native Storage API.

## 2. Storage Modes Overview
The extension offers two storage modes: **Local Mode** and **Cloud Mode**.

| Feature | Local Mode | Cloud Mode |
| :--- | :--- | :--- |
| **Storage Location** | `chrome.storage.local` (Local Browser) | `chrome.storage.sync` (Browser Account Sync) |
| **Multi-Device Sync** | No (Saved only on current browser) | Yes (Auto-synced via Chrome/Edge account) |
| **Folder Structure** | Isolated per platform and account | **Shared folder tree across all 4 platforms** |
| **Capacity Limit** | Ample space (usually 10MB+), fits large scale data | Limited by browser sync quotas (~100KB total) |
| **Activation** | Default mode | Enable manually in Settings |

## 3. Which mode should I use?

Local Mode — Recommended if you mainly use AIChatFolders on one device. Your folder data is stored locally in your browser.  
Cloud Mode — Recommended if you use AIChatFolders on multiple devices and want your folders to be available across them.

You can switch between the two modes at any time. However, switching modes does not automatically migrate or merge your existing data.

## 4. Two Independent Storage Systems
- **Isolated Spaces**: Local Mode and Cloud Mode operate in **completely independent** storage spaces.
- **No Automatic Migration**: Switching between Local Mode and Cloud Mode does **not** automatically merge or migrate existing folders.
- **Safe Switching**: Disabling Cloud Sync instantly reverts to Local Mode, preserving all previously created local folders intact.

## 5. Common Settings
To maintain a consistent experience across devices, common preferences (such as enabled AI platforms, native action sync toggles, and Cloud Sync state) are stored in `chrome.storage.sync`. Your settings preferences automatically sync across devices regardless of the active storage mode.