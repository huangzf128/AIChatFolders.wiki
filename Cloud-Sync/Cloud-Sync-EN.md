# Cloud Sync Guide

*Languages: **English** · [中文](Cloud-Sync-ZH) · [日本語](Cloud-Sync-JA)*

## 1. What is Cloud Sync?
**Cloud Sync** utilizes your browser's built-in account sync features (e.g., Google account sync in Chrome, Microsoft account sync in Edge) to seamlessly synchronize your folders and categorized chat references across multiple computers and devices.

- **No Third-Party Account Needed**: Relies strictly on official browser account sync mechanisms.
- **Disabled by Default**: Requires manual activation in the Settings page.

## 2. Core Rules & Mechanisms

### 2.1 Shared Folder Structure Across 4 Platforms
Due to strict browser Sync Storage quotas (8KB per item limit, ~100KB total limit), Cloud Mode applies the following rules:
- **Shared Folder Tree**: ChatGPT, Gemini, Claude, and DeepSeek **share a single folder hierarchy**. For instance, a folder created on ChatGPT will also appear when using Claude.
- **Isolated Chat References**: While the folder structure is shared, actual chat references remain strictly isolated by platform and account.

### 2.2 Behavior When Cloud Sync is Enabled
1. **First Activation**: Enabling Cloud Sync switches the view to the Cloud Storage zone. If synced data exists from another device, it will pull automatically. Otherwise, the folder tree starts clean for new cloud organization.
2. **Real-time Synchronization**: Changes made on one device (creating, renaming, or moving folders) will immediately refresh on active AI platform tabs on your other devices.

## 3. Enabling / Disabling Cloud Sync
1. Click the extension icon or open the **Settings** page.
2. Locate the **Cloud Sync** section.
3. Toggle **"Sync across devices"**:
   - **ON**: Switches all active platform tabs to the shared cloud folder tree.
   - **OFF**: Switches active tabs back to local storage, displaying your local folder structure.

## 4. Important Notes & Limits
- **Storage Capacity Notice**: Due to browser quotas (~100KB), Cloud Mode is ideal for core, essential folders and key chat bookmarks. Use Local Mode if organizing vast quantities of conversations.
- **Conflict Resolution**: If offline edits occur simultaneously on multiple devices, the browser's native sync handler determines the merged state (typically last-write-wins).
- **JSON Backup/Restore**: Exporting and importing JSON data in Settings primarily targets Local Mode data. Ensure you are in the intended mode before importing.
- 
## See also
- [`docs/features/CloudSync.md`](https://github.com/huangzf128/AIChatFolders/blob/main/docs/features/CloudSync.md) — the technical design doc this page is based on.
- [`docs/features/StorageOptimization.md`](https://github.com/huangzf128/AIChatFolders/blob/main/docs/features/StorageOptimization.md) — the on-disk format Cloud Sync builds on.
