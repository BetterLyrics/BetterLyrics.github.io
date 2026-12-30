# Data & Feedback

### Where are lyrics cached?

```
%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalCache\lyrics
```

You can also open the cache folder from [`Settings`](betterlyrics://settings/about) -> `About` -> `Cache`, or click **Clear Cache Files** there to delete the lyrics and album art caches (log files are kept).

### How to report issues? (Log location and diagnostics)

Please attach software logs when [reporting issues](https://github.com/jayfunc/BetterLyrics/issues/new/choose). The log location is as follows:
```
%LocalAppData%\Packages\37412.BetterLyrics_rd1g0rsrrtxw8\LocalCache\logs
```

Easier: go to [`Settings`](betterlyrics://settings/about) -> `About` -> `Diagnostics` and click **Export diagnostics**. This saves a `.zip` archive containing the logs, Windows event logs, WER crash reports, GPU/driver info, settings, environment/playback info and recent crash dumps (export progress is shown). For native crashes, enable crash dumps from the same section, reproduce the crash, then export diagnostics again to attach the dump.

> [!NOTE]
> The diagnostics package may contain song titles, file paths and device details.

### How to back up or migrate my settings?

Go to [`Settings`](betterlyrics://settings/about) -> `About` -> `App data` -> `Backup & restore`:

- **Export data** saves your app data (settings, databases, plugins and saved captures) as a `.zip` file.
- **Import data** replaces the current app data with the backup and restarts the app. The current data is backed up first and restored automatically if the import fails. Sign-in credentials (Last.fm, ListenBrainz, etc.) are stored separately and are not included in backups.
