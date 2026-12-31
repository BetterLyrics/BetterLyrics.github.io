# Lyrics Display

### Incorrect lyrics displayed (Mismatch)

- Please go to [Settings → Playback Source and Lyrics Processing](betterlyrics://settings/playbacklib/general) -> open the <AppIcon name="Wrench" /> wrench icon of your playback source -> `Configure Lyrics Sources` -> `Lyrics Search Strategy` and select `Best Match`.

  > Note: For each song, the first time using Best Match will take about 10 seconds. Please be patient.

- Or use the [Song & Lyrics](betterlyrics://lyrics/search) window to correct the match manually: edit the mapped Title/Artist/Album if needed, click `Search Lyrics`, select the right result and click `Save & Apply`. This pins that lyrics source to the song.

> [The Song & Lyrics](betterlyrics://lyrics/search) window can be opened in one of the following ways:
>
> - Move the mouse to the lower area of the window until the bottom control bar appears, click the <AppIcon name="MoreHorizontal" /> More button (ellipsis) on the right, and then select "Song & Lyrics".
> - Right-click the software icon in the system tray and select "Song & Lyrics".

### Lyrics are consistently early or late

- **Per song**: Open the [Song & Lyrics](betterlyrics://lyrics/search) window and adjust **Per-song lyrics offset** (positive values show lyrics earlier, negative values show them later). It is saved automatically, follows the current lyrics source and only applies to that song. You can also use the per-song lyrics advance / delay shortcuts (enable them under [Settings → App Appearance & Behavior → Shortcuts](betterlyrics://settings/app/shortcut)).
- **For a whole player**: Adjust **Playback source timeline offset** in that playback source's settings under [Settings → Playback Source and Lyrics Processing](betterlyrics://settings/playbacklib/general) (independent of the per-song offset and stacked with it).

### Lyrics keep moving back and forth (Timeline jumping)

Go to [Settings → Playback Source and Lyrics Processing](betterlyrics://settings/playbacklib/general) -> open the <AppIcon name="Wrench" /> wrench icon of your playback source -> disable `Lyrics Timeline Sync` or increase the `Lyrics Timeline Sync Threshold`.

### How do I save lyrics?

In the [Song & Lyrics](betterlyrics://lyrics/search) window, use **Save lyrics** (dropdown in the Lyrics Preview header) to export `.lrc` or `.ttml`. Format options (word-synced lyrics, translation, transliteration, combined lines), file name pattern and save folder are configured under [Settings → Playback Source and Lyrics Processing → Lyrics Processing → Lyrics Saving](betterlyrics://settings/playbacklib/lyricsprocessing).

### How to set up local lyrics sources?

**Step 1: Add Folder**
Go to [Settings → Media Library](betterlyrics://settings/medialib), click the `Add` button, add the folder where you store lyrics (or music files containing embedded lyrics), and ensure the switch on the right is set to **"On"**.

**Step 2: Prepare Files**
The software supports two methods:

1.  **External Lyrics Files (.lrc/.eslrc/.ttml)**
    When comparing, the software **does not distinguish word order** and **automatically ignores punctuation**.
    - **Recommended Naming:** `Artist - Title.lrc`
    - **Also Supports:** `Title Artist.lrc`
    - **Also Supports:** `Title (Live) - Artist.lrc`
    - _Example: When playing Taylor Swift's "Love Story", the filename `love_story_taylor_swift.lrc` can also be accurately identified._

2.  **Embedded Lyrics**
    If lyrics are already written into the tags of your local music files (.mp3/.flac, etc.), the software will also automatically read them.

> We recommend the following ways to check music file tag information:
>
> - [Music Tag](https://www.cnblogs.com/vinlxc/p/11347744.html): Browse local song metadata.
> - If **Step 1: Add Folder** is completed, go to the BetterLyrics `Music Gallery` and click the <AppIcon name="MoreHorizontal" /> three dots icon (···) on the right of a music entry to show parsed metadata (may differ from actual info).

> To ensure smooth matching for the **Embedded Lyrics** method, the following tools are recommended:
>
> - [Music Tag](https://www.cnblogs.com/vinlxc/p/11347744.html): Batch write **all metadata** into local music file tags.
> - [LDDC](https://github.com/chenmozhijin/LDDC): Batch write **verbatim lyrics** into local music file tags.

### Partial garbled text in lyrics

This is usually a default font setting issue. Go to [Settings → Lyrics Window Manager → Lyrics Style → Font Family](betterlyrics://settings/lyricswindowmgr) and select `Arial` (for CJK / Latin characters) to get the most stable display effect.

## How do I load local lyric files (.lrc, .ttml)?

To use local lyric sources (`local .LRC files`, `local .ESLRC files`, `local .TTML files`, and `local music files`), you must add the folder containing these files to [Settings → Media Library](betterlyrics://settings/medialib). Once added, BetterLyrics will be able to recognize and load them during playback.
