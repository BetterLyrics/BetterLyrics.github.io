# [Playback Source](betterlyrics://settings/playbacklib/general)

Configure the core logic for how BetterLyrics connects to and fetches data from various music players.

## Provider Management
- **Search playback sources**: Filter the provider list by display name or provider ID. While filtering, drag reordering is hidden.
- **Enable listening for new playback sessions**: The toggle in the toolbar to the right of the search box. When enabled, the app will automatically switch to listen to a newly started music player.
- **Media Source Providers List**: A drag-and-drop ordered list of your installed playback sources (e.g., Spotify, Apple Music, NetEase Cloud Music). Drag to prioritize which source BetterLyrics should try to connect to first. Disabled sources are dimmed and marked with a **Not listening** badge.

## Individual Provider Configuration

> [!NOTE]
> **Local Lyrics Search Provider:** If you enable or prioritize the Local Lyrics search provider, remember that you must add your local lyrics folder to the [Media Library](../media-library.md) first.

Click the <AppIcon name="Wrench" /> **wrench icon** next to any provider in the list to open its configuration panel. The panel has a breadcrumb bar at the top and a back button; its main page covers the provider's general options and links to three subpages: **Song info correction**, **Configure Album Art Sources** and **Configure Lyrics Sources**.

### Main Page
- **Listen to this playback source**: Toggle whether BetterLyrics should connect to this specific player at all.
- **Memory Reader**: For supported players, injects a memory reader to extract exact playback data bypassing the standard OS APIs. You can also import custom memory reader configurations.
- **Track listening history via Last.fm**: Enable sending scrobbles to Last.fm specifically for this source (available after signing in to Last.fm).
- **Track listening history via ListenBrainz**: Enable sending listens to ListenBrainz specifically for this source (available after connecting ListenBrainz).
- **Discord Presence**: Enable showing this player's activity in your Discord Rich Presence.
- **LX Music Server / Specific settings**: Some players have specific inputs (e.g., LX Music server URL, with a test button).
- **Lyrics Timeline Sync**: Set the sync threshold (0-1000 ms) used to keep lyrics aligned with the player's reported timeline.
- **Playback source timeline offset**: Manually offset lyrics timing (-5000 ms to +5000 ms, e.g. +500 ms to delay or -200 ms to advance) to compensate for audio delay. Only applies to the current playback source and is independent of, and stacked with, the per-song lyrics offset. Enable **Reset to 0 when switching songs** if the offset should be cleared on every track change.

### Subpages
- **Song info correction**: Lists the rules that rewrite the title, artist or album this player reports. Rules run in order and only affect this player. Use **New rule** to create a rule (template `{field}` placeholders, regex named groups or regex replace), **Insert example** to add a preset snippet, and **More** to import rules, export rules, restore defaults or remove all rules; **Search rules** filters the list and **Try it** previews the corrected result.
- **Configure Album Art Sources**: Drag-and-drop to prioritize where the app searches for missing album art, set **Target Size** (a target resolution for online sources), and toggle each source. If Last.fm is greyed out, it requires your own Last.fm Pro key — switch the credential mode under [Settings → Playback Source and Lyrics Processing → Integration](betterlyrics://settings/playbacklib/integration). Use **Sync to All Playback Sources** to overwrite the album art source switches and order of every other playback source with this provider's settings (confirmation required; cannot be undone).
- **Configure Lyrics Sources**: Prioritize lyrics sources (网易云, QQ音乐, LrcLib, etc.) and choose the **Lyrics Search Strategy**: **Sequential** (search the list in order and return the first result found) or **Best Match** (search all enabled sources and pick the highest match score). Adjust the **Minimum Match Threshold** (e.g., 60%; affects automatic search but not results in the Song & Lyrics window) globally or per-provider, and optionally **Ignore cache when searching** per provider. Use **Sync to All Playback Sources** to copy the lyrics source settings, search strategy, minimum match threshold and order to every other playback source (confirmation required; cannot be undone).
