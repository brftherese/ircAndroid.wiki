# IRC Android User Guide

This page explains how to install IRC Android, connect to your favorite networks, and make the most of the features that keep conversations available even when you are offline.

## Installing the App

1. Browse to the latest [GitHub Release](https://github.com/brftherese/ircAndroid/releases) and download `app-release.apk` plus the matching `app-release.apk.sha256` checksum.
2. (Optional) On your computer run `sha256sum app-release.apk` and verify the output matches the contents of the `.sha256` file.
3. Move the APK to your Android device and enable *Install unknown apps* for the browser or file manager you plan to use.
4. Open the APK to install. Updating to newer releases is as simple as repeating this process; profiles, scrollback, and highlights stay intact between upgrades.

## First Launch & Profiles

1. Tap **Add network profile**.
2. Enter the server, port, nick, user, and optional auto-join channels.
3. Toggle **TLS** for secure ports (e.g., 6697).
4. Expand **Advanced settings** for SASL credentials, highlight terms, quiet hours, and appearance tweaks.
5. Save the profile, then hit **Connect**. Each profile remembers the entire form, so you can switch between networks quickly.

## Everyday Navigation

- **Sidebar chips** show all buffers (status, channels, PMs) plus unread/highlight counts. Swipe in from the left edge or tap the hamburger icon to open it.
- **Mentions drawer** lives behind the @ badge in the top bar and lists the last 100 highlights with jump-to-buffer shortcuts.
- **Composer** accepts text or slash commands like `/join`, `/part`, `/msg`, `/whois`, `/search`, `/me`, `/raw`. Autocomplete appears for `/` commands and `@nick` mentions.
- **Commands button** next to **Join** opens a command palette with validated templates for `/whois`, `/invite`, `/topic`, and `/ignore`. Fill the fields, then tap **Insert** to drop the command into the composer or **Send** to dispatch it immediately.
- **Context menus** appear when you long-press usernames or chat rows, enabling moderation actions (op/deop/voice/kick/ban) if your nick has those modes.
- **Dismissable service buffers**: Tap the × on Auth/NickServ/PM chips to hide them until new activity appears.

## Offline Behavior & Scrollback

- The app caches roughly 5,000 events (~30 days) per buffer using Room, so history opens instantly even without connectivity.
- When the server supports `CHATHISTORY`, the client backfills the gap after reconnecting so you do not miss missed messages.
- Settings, highlights, and mentions persist via DataStore. Sending messages while offline is disabled for now; wait for the socket indicator to report connected before chatting.

## Notifications & Quiet Hours

- Grant the notification permission on Android 13+ when prompted.
- Highlights trigger notifications for DMs or words you configure in Advanced settings.
- Quiet hours let you mute alerts between two local times (e.g., 23:00–07:00). Mentions still log silently in the drawer.

## Appearance & Accessibility

- **Force light (e-ink) mode** keeps high contrast even if the phone is in dark mode.
- Adjust the **Font scale** and toggle the **Compact layout** to fit more lines on tablets or large phones.
- Additional themes are on the roadmap in `TODO.md` (parity backlog).

## Link Previews & Media Viewer

- When someone posts a link, the first URL in the message unfurls into a card that shows the host, title, description, and (when available) the Open Graph thumbnail.
- Tap the thumbnail to launch a full-screen media viewer with pinch-to-zoom and pan support so you can inspect images without leaving the chat.
- Visit **Settings → Link previews** to disable previews entirely or tap **Clear cached previews** if you want to flush the 10-minute in-memory cache.
- Cards always include the original link target; tapping outside the thumbnail opens the site in your browser.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| APK will not install | Ensure Install unknown apps is enabled for the app you used to open the APK. |
| TLS handshake fails | Double-check host/port/TLS combo; try another network to avoid captive portals. |
| Highlights do not notify | Confirm notification permission is allowed, highlight terms are set, and quiet hours are off. |
| Scrollback missing | Stay connected long enough for sync, then reconnect to trigger the 30-day CHATHISTORY backfill. |
| Commands rejected | Use `/raw` to send the exact command and inspect Status buffer numerics for server errors. |

## Feedback & Support

- Open GitHub issues for bugs or feature ideas. Include server logs or repro steps when possible.
- Check `README.md` and `TODO.md` for roadmap context before filing duplicates.
