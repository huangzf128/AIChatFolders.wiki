# Cloud Sync

*Languages: **English** · [中文](Cloud-Sync/ZH) · [日本語](Cloud-Sync/JA)*

> Optionally store your folders and saved chats in your browser's own sign-in sync (`chrome.storage.sync`) instead of only on this one device — controlled by a single switch on the options page. **Off by default.**

## Overview

Cloud Sync lets AI Chat Folders keep your folder structure — and, per account, which chats are filed where — in sync across every device where you're signed into the same browser profile. It piggybacks entirely on **your browser's own account sync** (e.g. Chrome Sync); this extension does not run its own server and does not send your data anywhere else.

Local storage and cloud storage are **two completely independent stores**. Flipping the toggle changes which one the extension reads and writes to — it never copies, merges, or migrates data between them.

## For Users

### What changes when you turn Cloud Sync on

- **One shared folder tree.** Instead of each platform (ChatGPT / Claude / Gemini / DeepSeek) and each logged-in account having its own separate set of folders, there is now a **single folder tree** shared by everything — same names, same colors, same nesting, everywhere.
- **Which chats are filed where stays per account.** A chat only ever exists on one platform under one account, so *that* part is still tracked separately per platform+account. You'll see the shared folders, but only the chats that actually belong to whichever account you're currently signed into on that site.
- **It syncs across your devices** the same way your bookmarks or other extensions' settings do — through your browser's own sign-in sync. Not instantly, but usually within seconds to a couple of minutes once your browser gets a chance to sync.
- **Account-level settings, like "hide chats already saved to a folder", follow the mode too.** They stay per-account either way, but in Cloud mode they live in the cloud instead of only on this device.

### What changes when you turn it off

- The extension goes back to reading/writing **only this device's local storage**, exactly like before Cloud Sync existed.
- **Nothing in the cloud is deleted.** Your cloud data stays exactly where it was — if you turn Cloud Sync back on later (on this device or another), it's still there.

### Turning it on for the first time starts fresh

The very first time you enable Cloud Sync (and no other device has used it yet), the shared cloud folder tree is **empty** — your existing local folders are *not* copied over automatically. You start building your folder structure fresh in cloud mode. See "Why no automatic migration?" below.

### Requirements

You need to be **signed into your browser** with sync enabled (e.g. signed into your Google Account in Chrome, with sync turned on). If sync is off, disabled by an enterprise/organization policy, or you're not signed in, cloud data simply won't propagate anywhere — it stays local to that one browser instance, defeating the point.

### No conflict resolution between devices

If you edit the same folder on two devices at nearly the same moment (before they've had a chance to sync), there's no special merge logic — whichever change reaches the cloud last simply wins. This is expected to be rare in normal use, but worth knowing.

### Export / Import — local only, for now

The **Export JSON** / **Import JSON** buttons on the options page currently only cover **local storage** (`chrome.storage.local`). If you're in Cloud Sync mode, Export/Import does not yet include your cloud-side folders, chat references, or account settings. Extending Export/Import to also cover cloud-mode data is tracked as a known limitation / TODO — see [`docs/features/CloudSync.md`](https://github.com/huangzf128/AIChatFolders/blob/main/docs/features/CloudSync.md#known-limitations).

### Why no automatic migration between Local ↔ Cloud?

Local folders (per platform+account) and the cloud's single shared tree are built completely independently, often over a long time, across accounts with their own separate IDs. There's no reliable way to automatically decide "this local folder and that cloud folder are the same thing" — guessing by name risks silently merging two folders that just happen to share a name. Rather than risk that, switching modes intentionally starts fresh, and you carry over anything important by hand.

## For Developers

### Where the data actually lives

| Purpose | Storage area | Key | Notes |
|---|---|---|---|
| Global toggle (cloud on/off) + per-platform enabled/sync flags | `chrome.storage.sync` | `acf_setting` | Single shared item, `{ td, snc, cs }` — see `GlobalSetting` in `Folder.ts`. |
| Shared folder tree (cloud mode) | `chrome.storage.sync` | `acf_folders` | One item, folders only (no chat leaves). Same compact `StoredNode` shape as local storage. |
| Chat-to-folder references (cloud mode, per platform+account) | `chrome.storage.sync` | `acf_c_{platformCode}_{sanitizedUserId}_{chunkIndex}` | Chunked — see below. |
| Account settings, e.g. `hideChat` (cloud mode, per platform+account) | `chrome.storage.sync` | `acf_s_{platformCode}_{sanitizedUserId}` | No chunking needed — always small. |
| Everything (local mode) | `chrome.storage.local` | `acf_{platformId}_{sanitizedUserId}` | Unchanged from before Cloud Sync existed — folders, settings, and the id counter all in one item. |

`platformCode` is a small integer from `PLATFORM_CODES` in `Folder.ts` (not the platform name itself), used to keep sync keys short.

### Local vs. Cloud: two independent stores, not a cache

Every folder-tree method in `FolderManager` (`addFolder`, `saveChatToFolder`, `reorder`, …) goes through one choke point — `getStorageData()` / `saveStorageData()` — which branches on the `cs` flag and calls either the local pair or the cloud pair of read/write methods. Neither branch ever reads from the other's store. There is no merge step anywhere in this feature — flipping the toggle just changes which branch runs on the *next* call.

### Chunking chat references

`chrome.storage.sync` caps a single item at 8,192 bytes. Since one account's list of saved chats could, over time, grow past that, chat references (`{ id, nm, fid }`) are packed into multiple chunks that each stay under `MAX_SYNC_CHUNK_BYTES` (7,000 bytes, leaving headroom for JSON/key overhead). On every save, the account's entire chat-ref set is **repacked from scratch** — simpler than tracking incremental deltas, and cheap at the scale these lists actually reach in practice. Any now-unused trailing chunk key (e.g. after deleting enough chats that fewer chunks are needed) is removed on write.

## Storage Capacity & `chrome.storage.sync` Quotas

`chrome.storage.sync` is a shared browser resource — the limits below are enforced by the browser itself, not by this extension. As of writing, Chrome documents these limits (check [Chrome's official docs](https://developer.chrome.com/docs/extensions/reference/api/storage) for the current numbers, since they can change between browser versions):

| Limit | Value |
|---|---|
| Total bytes, all items combined | ~102,400 bytes (100 KB) |
| Bytes per single item | 8,192 bytes (8 KB) |
| Max number of items | 512 |
| Write operations per hour | 1,800 |

### Roughly how much can this extension store, given those limits?

These are rough, back-of-envelope estimates based on the compact on-disk format described above — actual capacity varies with folder-name length, nesting depth, and chat-title length:

- **Folders**: the whole shared tree lives in *one* item (`acf_folders`), capped at 8 KB. With the abbreviated on-disk format, that works out to roughly **~100 folders** total (fewer with long names or deep nesting, more with short names).
- **Saved chats**: chat-ref chunks — and everything else this extension stores in `chrome.storage.sync` — share the **same 100 KB total pool**. After leaving room for `acf_folders` and the small setting/account-settings items, that leaves roughly ~90 KB for chat-ref chunks: around 12–13 chunks at ~7 KB each, or very roughly **several hundred up to about ~1,000 saved chats in total**, shared across *every* platform and account signed in under that browser profile — not per account.

That last point matters: if you use Cloud Sync across four platforms and several accounts, they're all drawing from the **same** 100 KB pool, not four (or more) separate ones.

### What happens if you hit the limit

`chrome.storage.sync.set()` fails once an item or the total quota would be exceeded. This extension does not currently show a dedicated in-UI warning for that case — a failed save shows up in the browser console, but nothing in the panel itself. If you're managing a very large number of folders or chats, this is worth keeping in mind.

## FAQ

**Does Cloud Sync send my data to AI Chat Folders' own servers?**
No. This extension has no server. It only writes to `chrome.storage.sync`, which your browser syncs using your own sign-in account — the same mechanism your browser uses for bookmarks and other extension settings.

**Does it copy or back up my actual conversations?**
No — same as local mode. Only folder names/colors and `{ chat id, title }` references are ever stored. The conversation content itself always stays on the AI platform.

**If I turn Cloud Sync off and then back on, do I get my cloud folders back?**
Yes — turning it off doesn't delete anything from the cloud. Turning it back on shows you exactly what was there.

**Can I merge my local folders into the cloud tree (or vice versa)?**
Not automatically — see "Why no automatic migration?" above. You can recreate the structure by hand, or use Export/Import JSON as a starting point.

## See also
- [`docs/features/CloudSync.md`](https://github.com/huangzf128/AIChatFolders/blob/main/docs/features/CloudSync.md) — the technical design doc this page is based on.
- [`docs/features/StorageOptimization.md`](https://github.com/huangzf128/AIChatFolders/blob/main/docs/features/StorageOptimization.md) — the on-disk format Cloud Sync builds on.
