# The Lounge Parity Notes

This page mirrors `docs/thelounge-parity.md` and tracks how closely the Android client matches The Lounge web client/server.

Last updated: 2025-11-26

## Snapshot

### Android Client Highlights

- Compose-based UI (`MainActivity.kt`) with multi-buffer chat, sidebar navigation, mentions drawer, slash commands, moderation menus, search, quiet hours, notifications, and cached link previews.
- DataStore helpers (`Prefs.kt`, `MentionsStore.kt`, `NetworkProfilesStore.kt`) persist identity, highlights, and multi-network profiles.
- Room (`ChatDatabase`, `ScrollbackStore`) mirrors scrollback with a 30-day / 5k-row cap per buffer.
- Full-screen settings sheet covering identity, highlights/ignores, NickServ/SASL, quiet hours, and typography, plus NickServ Identify/Register helpers.
- Force-light accessibility toggle to pin a high-contrast theme regardless of system mode.
- Orientation resilience via `rememberSaveable` so connection form, active buffer, and composer survive rotations.
- Service/PM buffer chips include an inline close action like The Lounge.
- `draft/chathistory` replay fetches missed messages on reconnect.
- Link previews rendered client-side via `LinkPreview.kt`, including Open Graph thumbnails, a pinch-to-zoom media viewer, and a 10-minute cache with Settings toggle/cache clear controls.
- Command palette dialog inside `MainActivity.kt` mirrors The Lounge slash helpers with validated templates for `/whois`, `/invite`, `/topic`, and `/ignore`.
- `ConnectionService.kt` keeps the IRC socket running in a foreground service with a persistent notification.

### The Lounge Highlights

- Vue client under `thelounge/client/components` with Pinia-style stores in `client/js`.
- Node.js daemon (`server/server.ts`, `clientManager.ts`, `storageCleaner.ts`) keeps sessions alive server-side.
- Plugin ecosystem in `server/plugins` (web push, uploader, auth, STS, storage).
- Config defaults defined in `defaults/config.js` (prefetch, uploads, theme, WEBIRC, etc.).
- Shared protocol helpers in `shared/` and comprehensive tests in `test/`.

## Feature Parity Matrix

| Area | The Lounge reference | Android status | Notes |
| --- | --- | --- | --- |
| Mentions drawer/badges | `client/components/Mentions.vue`, `client/js/store/mentions.js` | ✅ Done | Compose mentions drawer + persisted highlights mimic upstream behavior. |
| Buffer unread markers | `client/components/Buffer.vue` | ✅ Done | Scroll markers + dividers implemented. |
| Link previews | `client/js/plugins/preview.js` | ✅ Done | Compose cards show OG thumbnails, tap-to-open media viewer, Settings toggle, and cache clear action (first URL per message for now). |
| Multi-network profiles | `client/components/NetworkForm.vue` | ⚠️ Partial | Profiles saved but only one live connection at a time. |
| Always-on host/auth | `server/server.ts`, `clientManager.ts` | ⚠️ Partial | Foreground service handles single user; no multi-user daemon. |
| Server-side history | `server/plugins/messageStorage/*` | ⚠️ Partial | Local Room mirror + CHATHISTORY replay; no shared backend sync. |
| Web push/offline alerts | `server/plugins/webpush.ts` | ❌ Missing | Android only has local notifications. |
| File uploads/media proxy | `server/plugins/uploader.ts` | ❌ Missing | No upload UI or proxy support yet. |
| Prefetch policies/caching | `defaults/config.js` prefetch keys | ⚠️ Partial | Previews lack caching/toggles. |
| Advanced command helpers | `client/components/Windows/Input.vue` slash helper UI | ⚠️ Partial | Command palette covers `/whois`, `/invite`, `/topic`, `/ignore`; `/notice`, `/away`, `/query`, and autocomplete tie-ins still pending. |
| Themes/plugins | `client/components/Settings/Appearance.vue`, `server/plugins` | ❌ Missing | Single theme, no plugin surface. |
| Advanced network plumbing | `defaults/config.js` (WEBIRC, identd, STS) | ❌ Missing | UI only exposes basic TLS/SASL options. |
| User/account management | `server/command-line`, `defaults/config.js` | ❌ Missing | No multi-user auth flows in Android. |

## Detailed Notes

### Mentions Drawer

- **Upstream:** `Mentions.vue` + `store/mentions.js` store highlights in LocalStorage with badges and clear actions.
- **Android:** `MentionsStore.kt` + Compose dialog persist 100 entries, show badges on chips, and jump to buffers, matching upstream behavior.

### Buffer Markers & Unread

- **Upstream:** `buffer.marker` indicates newest unread line; UI inserts a divider.
- **Android:** `pendingScrollTime`/`lastRead` state replicates the divider, highlight counts, and resets when activating a buffer.

### Link Previews

- **Upstream:** Server plugin fetches metadata and pushes `msg.previews` to the client.
- **Android:** `LinkPreview.kt` fetches metadata on-device with size/time limits, caches results in a 10-minute LRU store, exposes a Settings toggle with cache clear button, and surfaces OG thumbnails that open a pinch-to-zoom media viewer. Remaining gaps: persistent/disk cache and multi-preview-per-message support.

### Multi-Network Profiles

- **Upstream:** Simultaneous networks per user.
- **Android:** `NetworkProfilesStore.kt` stores multiple configs, but the UI connects to one at a time; multiple sockets remain future work.

### History Replay

- **Upstream:** `CHATHISTORY`/`znc.in/playback` ensures missed messages replay automatically.
- **Android:** Requests `draft/chathistory` capability and fetches events after reconnect using the last persisted timestamp per buffer.

## Parity Gaps & Actions

1. **Always-on multi-user host** – need daemon/back-end integration to rival Lounge’s Node service.
2. **Server-authoritative history** – explore syncing Room store with a Lounge backend or providing export/import.
3. **Push notification relay** – consider FCM or bridging to Lounge `webpush` plugin for offline alerts.
4. **File uploads/media proxy** – spec share-sheet uploads and align with Lounge’s uploader plugin (media viewer landed, uploads still open).
5. **Prefetch/storage policies** – need disk-backed cache, per-network caps, and multi-link previews even though in-memory caching + toggles shipped.
6. **Theme & plugin support** – add user-selectable palettes and an extension surface.
7. **Advanced network features** – expose WEBIRC, identd/oidentd, STS, lockNetwork, etc.
8. **Account management** – determine approach for multi-user credentials or rely on server auth only.

## Backlog Snapshot

| ID | Item | Status | Notes |
| --- | --- | --- | --- |
| TL-01 | Persist scrollback locally | ✅ Done | Room-based cache with pruning. |
| TL-02 | Multi-network simultaneous sessions | Todo | Requires multi-socket refactor. |
| TL-03 | Configurable link preview policy | ✅ Done | Link previews toggle + cache clear landed; future stretch: per-network caps/persistent storage. |
| TL-04 | File upload/share-sheet | Todo | Needs uploader endpoint contract. |
| TL-05 | Push/relay notifications | In progress | Design FCM + Lounge bridge. |
| TL-06 | Theme presets | In progress | Force-light done; more palettes needed. |
| TL-07 | Advanced connection options | Todo | Map `defaults/config.js` options to UI. |
| TL-08 | In-app documentation/onboarding | In progress | Continue surfacing wiki content in-app. |
| TL-09 | Dev workflow automation | Blocked | Requires documenting Android Studio Live Edit setup. |

Keep this page in sync whenever parity work lands so contributors know where help is needed.
