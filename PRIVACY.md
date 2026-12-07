# Privacy

MyLifeOS is a personal app. It has no account, no server of its own, no analytics, no tracking and no crash reporting. What you enter stays on your own devices.

## What is stored, and where

- **Your data:** one file, `lifeos.json`, in `~/Library/Application Support/MyLifeOS` on the Mac (Settings → Data & Backups shows the folder). Daily backups sit next to it in `Backups`.
- **Your Anthropic API key,** if you add one: in the macOS Keychain, never in the data file.
- **The widget's summary:** today's Top 3, habits and next task, in `~/Library/Application Support/MyLifeOS Widget`, so the widget can show them.
- **Markdown export,** if you turn it on: the folder you choose.
- **On the iPhone:** the app's own folder (visible in the Files app), and the shared App Group its widgets read.
- **On Windows:** the same `lifeos.json` in `%APPDATA%\MyLifeOS`, and your API key, if you add one, in Windows Credential Manager.

## What leaves your device, and when

- **The coach,** only if you've saved your own API key: the chat, the weekly letter, the yearly review and the smarter task sorting send what they need to Anthropic. Journal pages marked private are never sent. Amounts from Money are sent only if you allow it in Settings.
- **Claude Desktop and Claude Code,** only if you connect them: they read your data through MyLifeOS on this Mac, and what you ask them goes to Anthropic under your own Claude account.
- **The daily photo:** loaded from Unsplash (a public image; nothing about you is sent). With your own Unsplash key, photos come through Unsplash's API.
- **The update check:** once a day the Mac app reads a small public file from GitHub to see whether a new version is out. Nothing about you is sent. Settings → About turns it off.
- **Feedback:** Help → Send Feedback opens a new GitHub issue in your browser with the app and macOS version filled in. You see it before anything is sent, and it never includes your data.

Nothing else leaves your device.

## What MyLifeOS reads

- **Calendar and Reminders,** when you turn them on: read on the Mac through macOS. The app adds only the events you create for tasks.
- **Mail and Outlook,** when you turn on email follow-ups: read on the Mac, read-only. MyLifeOS never sends, deletes, moves or changes email.
- **Apple Health:** on the Mac, the file the Health Shortcut exports to iCloud Drive; on the iPhone, steps, exercise and sleep, read only, and only for habits you link to them. MyLifeOS never writes to Health.

## Moving data between devices

Export and import (Mac ↔ iPhone) are files you send yourself, by AirDrop, Files or any other way you choose. MyLifeOS doesn't upload them anywhere.

## If something goes wrong

If MyLifeOS quits unexpectedly, macOS keeps a crash report in Console → Crash Reports. MyLifeOS doesn't send it anywhere. You can attach it to feedback if you want to; read it first.

## Deleting everything

Quit MyLifeOS and delete the `MyLifeOS` folder in `~/Library/Application Support` (and `MyLifeOS Widget` next to it). On Windows, uninstall MyLifeOS and delete `%APPDATA%\MyLifeOS`. Your API key can be removed in Settings or in Keychain Access. On the iPhone, deleting the app deletes its data.
