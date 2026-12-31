# [Media Library](betterlyrics://settings/medialib)

Manage your local music folders and scanning behaviors.

## Media Sources
You can add multiple directories to scan for local audio files. Use the **Add** split button in the page header: click it directly to add a local folder, or open its dropdown to choose **Local Folder**, **SMB**, **FTP** or **WebDAV**. The following source types are supported:
- <AppIcon name="Folder" /> **Local Folder**: Standard local drives and directories.
- <AppIcon name="PlugConnected" /> **SMB**: Windows network shares.
- <AppIcon name="Globe" /> **FTP**: Standard FTP servers.
- <AppIcon name="Cloud" /> **WebDAV**: Web-based distributed authoring and versioning servers.

For remote sources, fill in the server address, port, username, password and path (the **Name** can be left blank to auto-generate one). In the add-source dialog you can also drag a folder (or an FTP link for FTP sources) into the dialog instead of browsing.

## Folder Configuration
Click on any added folder in the list to expand its advanced settings (use the toggle on the card to enable or disable a source):

- **Name**: Assign a custom display name for this media source.
- **Music File Parsing Pattern**: Specify how to extract song info from file names when built-in tags are missing (e.g., `{Artist} - {Title}`). Leave blank to use the default strategy.
- **Lyrics File Parsing Pattern**: Specify the naming convention for local lyrics files (e.g., `{Artist} - {Title}`) to link them accurately. Leave blank to use the default matching strategy.
- **Last Sync Time**: Displays the last time this folder was scanned.
  - **Sync now**: Click the button to immediately run a differential scan.
  - **Perform forced sync**: Force a re-resolution of metadata from the remote database. Useful when there are problems with the local database or when a full refresh is required.
- **Auto-sync Frequency**: Automatically checks for file changes at a set interval (Never, Every 15 Minutes, Every Hour, Every 6 Hours, or Every Day). Applies to both local and remote sources.
- **Real-time Monitoring**: (Local folders only) Automatically syncs when file changes are detected.
- **Scan subdirectories**: Toggle whether to recursively scan folders inside this path.
- **Remove from app**: Unlink this folder from your media library. Original files and folders in the path will not be deleted.

> [!NOTE]
> After changing a parsing pattern, click **Sync now** manually to apply the new rules.

The page header also contains an **Open Music Gallery** button.
> [!TIP]
> **Local Lyrics:** If you want to use local `.LRC`, `.ESLRC`, or `.TTML` lyric files (or local music files), you must add the folder containing them to this Media Library so they can be recognized.
