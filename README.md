# Arkora

A family hub for everyday life. It runs on one Windows PC at home, and everyone opens it in the
browser: on that PC, or on their phone through Tailscale, as an Android app or from the home screen.
Everyone has their own login and sees only their own data.

Its first module is **Vikora**, the calendar and week planner: Google Calendar as Day, Week, Month and
Year views, lectures from a timetable link, courses and the study time they need, a task list, and a
planner that fills the free hours of the week. The start page is the week, with what is due today
beside it. More modules follow.

## Status

**No version is published here yet.** When one is, it appears under **Releases**, and installed copies
of Arkora find it with their daily check for a newer version.

## What you need

- **A Windows PC that stays on**, with 64-bit Windows 10 or 11.
- **A Google account** for your calendars.
- For phones: **Tailscale**, free for personal use, on the PC and on every phone. The Android app needs
  Android 8.0 or newer.
- **A second place for the backups**: another drive, a USB stick, or a folder that syncs to the
  cloud, such as OneDrive.

## Install

1. Under **Releases**, open the newest version and download its installer, such as
   `Arkora-3.0.0.exe`.
2. Open it. Windows may say "Windows protected your PC", because Arkora isn't signed by a known
   publisher: choose **More info**, then **Run anyway**.
3. Follow the installer's steps. It needs no administrator rights and no Java: Arkora brings its own.
4. Click **Arkora** on the desktop.

Arkora is installed for your Windows user only, and keeps its data on your PC, in
`%LOCALAPPDATA%\Arkora`. Uninstalling it keeps the data.

## Security

To report a security problem, see [SECURITY.md](SECURITY.md). Please don't open a public issue for it.

## Licence

Arkora is free to use, and comes as it is, without any warranty. It may not be sold. See
[LICENSE.txt](LICENSE.txt).
