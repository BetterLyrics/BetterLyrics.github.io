# [About](betterlyrics://settings/about)

The **About** page contains app updates, the Getting Started tour, cache and diagnostics tools, backup and restore, open source license information, and links to the project.

## Updates

- **Check for updates**: Manually checks for a new version and shows the last checked time.
- When an update is available, use **Update in Microsoft Store** to open the store page.

## :icon[QuestionCircle] Getting Started

- **Replay Guide**: Reopens the five-step Getting Started tour, which introduces the system tray, lyrics windows, playback and lyrics sources, and personalization. The guide appears automatically on first launch; closing it marks onboarding as complete.

## :icon[Folder] Cache

- **Open in File Explorer**: Opens the cache folder (lyrics cache, album art cache and logs).
- **Clear Cache Files**: Deletes the lyrics cache and album art cache. Log files are kept.

## :icon[PulseSquare] Diagnostics

- **Export diagnostics**: Saves a `.zip` archive to help with issue reports, with progress shown while packing. It contains the application logs, Windows event logs, WER crash reports, GPU/driver info, `settings.json`, environment/playback info and recent crash dumps.
  > [!NOTE]
  > The diagnostics package may contain song titles, file paths and device details.
- **Crash dumps**: For native crashes, Windows can be configured to save a crash dump when BetterLyrics crashes.
  - When crash dumps are disabled, a **Crash dumps recommended** notice offers **Enable crash dumps**. This writes the Windows Error Reporting LocalDumps setting and requires administrator permission (UAC). The dump can be several hundred MB.
  - When enabled, a notice reports **Crash dumps enabled** and offers **Disable**.
  - To attach a dump: enable crash dumps, reproduce the crash, then export diagnostics again.

## :icon[Database] App Data

- **Open in File Explorer**: Opens the app data folder, which holds settings, databases, plugins and saved captures (screenshots, recordings, share images and album art).
- <AppIcon name="History" /> **Backup & restore**:
  - **Export data**: Saves the app data folder as a `.zip` backup.
  - **Import data**: Replaces the current app data with a backup `.zip` and restarts the app. The backup is validated first, the current data is backed up before overwriting and restored automatically if the import fails. Sign-in credentials (Last.fm, ListenBrainz, etc.) are stored separately and are not included in backups.

## :icon[Document] Open Source Licenses

- **View**: Opens a license viewer listing the third-party components bundled with the app and their license notices, together with the GPL-3.0 license for BetterLyrics itself.

## Credits

Click the <AppIcon name="Heart" /> **heart** button next to the version number to play the interactive CRT-style credits sequence. While it is playing, press `Space` to pause, `↑`/`↓` to change speed, `←`/`→` to jump between chapters, `R` to rewind, and `Esc` (or click anywhere) to exit.

## Project Links

The page also provides links to the User Guide, Privacy Policy, Terms of Service, Feedback, Donate, contributors and sponsors.

NDI® is a registered trademark of Vizrt NDI AB.
