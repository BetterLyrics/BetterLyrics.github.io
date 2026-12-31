# [Song & Lyrics](betterlyrics://lyrics/search)

The **Song & Lyrics** window shows how the lyrics for the current song were resolved and lets you correct them when a match is wrong. It combines song info mapping, manual lyrics search, per-song lyrics offset, diagnostics and a lyrics preview in one place.

## Opening the Window

- Right-click the BetterLyrics icon in the system tray and choose **Song & Lyrics**.
- Hover over the bottom edge of a lyrics window until the control bar appears, click the <AppIcon name="MoreHorizontal" /> **More (...)** button and choose **Song & Lyrics**.

## Song Info & Diagnostics (Left Column)

### Song Info
Edit the metadata used to search lyrics. The original values reported by the playback source are shown above, and the matching fields below can be changed freely:

- **Title / Artist / Album**: Type the corrected value under **Mapped as**. Right-click the field for the context menu: Cut, Copy, Paste (when the clipboard contains text), Undo, Select All, and **Convert selected Romaji to Kanji** (when text is selected). The reset button next to the field restores the original value.
- **Duration**: The current track duration reported by SMTC.
- **Mark as Instrumental**: Treat the song as instrumental. Saving this replaces the lyrics with the instrumental placeholder.
- **Search Lyrics / Stop Search**: Run a new search across all enabled lyrics sources using the mapped metadata, or stop a search in progress.
- **Ignore cache when searching**: Skip cached search results and query every source again.

Use the copy button next to the **Song Info** heading to copy a search link (`betterlyrics://lyrics/search/title=...&artist=...&album=...`).

> [!NOTE]
> Mappings only match by the song's title, artist and album metadata, so they are independent of the playback source. Changing the player that reports the same song keeps using the same mapping.

### Current Playback
Displays the playback source currently feeding BetterLyrics (name and ID).

### Active Lyrics
A live readout of the lyrics that are actually being displayed:

- **Title / Artist / Album / Duration** of the matched lyrics
- **Lyrics Language**
- **Lyrics Provider** (click the provider name to open its reference link)
- **Transliteration Provider** and **Translation Provider**
- **Match Percentage**

### Per-song Lyrics Offset
Fine-tune timing for this song only. The slider ranges from -5000 ms to +5000 ms:

- **Positive values** show the lyrics earlier, **negative values** show them later.
- The offset follows the current lyrics source and is saved automatically.
- It is only adjustable while the lyrics source is pinned (see below). Pin a source by saving a search result as the song's lyrics source.
- It is independent of, and stacks with, the [playback source timeline offset](/docs/settings/playback-source-and-lyrics-processing/playback-source), and is stored per song and per lyrics source.
- Offsets embedded in LRC (`[offset]`) and TTML (`lyricOffset`) files are applied automatically at parse time before this adjustment.

You can also adjust the offset with the **per-song lyrics advance / delay shortcuts** in [Settings → App Appearance & Behavior → Shortcuts](betterlyrics://settings/app/shortcut) (100 ms per press, with a toast showing the current offset).

## Lyrics Sources & Results (Middle Column)

At the top, badges show how lyrics are currently picked for this song:

- **Manual**: A lyrics source is pinned for this song (shows the pinned provider).
- **Auto**: Automatic search (shows the current strategy, Sequential or Best Match, and the provider in use).
- **Instrumental**: The song is marked as instrumental.

On the right of this header, **Redirect to** shows the provider of the currently selected search result, or **Not selected**.

Below is the list of results returned by every enabled lyrics source (before searching, it shows a hint to click **Search Lyrics** to start). Each entry shows the provider, metadata, **Match Percentage** and indicators for **Word-by-word**, **Translation** and **Transliteration** availability. Use **Sort by match** to sort results by match percentage; otherwise they keep the source priority order configured in [Playback Source](/docs/settings/playback-source-and-lyrics-processing/playback-source). While searching, a per-source **Stop** button appears; failed entries offer a **Retry** button.

## Lyrics Preview (Right Column)

Selecting a result (or viewing the lyrics currently in effect) shows them here; until a result is selected, the preview shows a hint to choose a search result:

- The track selector lists every available track (Original, Translation, Transliteration, etc.) with language, word-by-word and provider tags.
- Click the play button next to any line to seek to that line.
- Use **Save lyrics** to export the lyrics as `.lrc` or `.ttml`. Format options, file name pattern and save location are configured under [Settings → Playback Source and Lyrics Processing → Lyrics Processing → Lyrics Saving](betterlyrics://settings/playbacklib/lyricsprocessing).

## Saving & Resetting

- **Save & Apply**: Applies the mapped song info, the selected lyrics source (pinning it to this song) and the **Instrumental** flag, then reloads lyrics for the current song. Lyrics offset changes are saved automatically and do not need to be applied.
- **Reset Mapping**: Removes the saved mapping for this song and restores automatic lyrics lookup.
