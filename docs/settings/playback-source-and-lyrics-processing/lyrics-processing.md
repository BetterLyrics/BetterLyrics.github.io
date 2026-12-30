# [Lyrics Processing](betterlyrics://settings/playbacklib/lyricsprocessing)

Configure how raw lyrics are parsed, translated, adjusted and saved.

## Lyrics Translation
- **Enable Translation**: Prioritizes translations embedded in the lyrics; if there is no match, requests machine translation from the LibreTranslate server.
- **Target Language**: Select the language you want foreign lyrics translated to.
- **LibreTranslate**: Enable a self-hosted or public LibreTranslate server for machine translation instead of relying on built-in API limits. Enter the **Server Address** and use **Test Server** to check connectivity.

## Transliteration
Enable phonetic guides above the lyrics text to help you sing along:
- **Pinyin**: For Mandarin Chinese.
- **Jyutping**: For Cantonese Chinese.
- **Romaji**: For Japanese.
- **Romaja**: For Korean.

## Text Adjustments
- **Chinese Preference**: Selecting **Unspecified** preserves the original lyrics; selecting **Simplified Chinese** (T2S) or **Traditional Chinese** (S2T) performs machine conversion on the original lyrics.
- **Lyrics Filter**: Removes non-textual information such as lyrics and composition credits.

## Fallback & Behavior
- **Lyrics not found handling method**: Choose whether to **Show message** or **Hide lyrics area** when a search fails. You can also set a **Custom message** (leave empty to use the default).
- **Max Search Attempts**: Set how many times the app should attempt to fetch lyrics before giving up (1-10, default 3).

## Lyrics Saving
Default options for exporting lyrics from the [Song & Lyrics](/docs/settings/playback-source-and-lyrics-processing/song-and-lyrics) window (**Save lyrics** → `.lrc` / `.ttml`):
- **Save as Word-Synced Lyrics**: Save word/syllable-level timing when available.
- **Include Translation** and **Include Transliteration**: Include the translated and transliterated tracks.
- **Combine Original, Translation, and Transliteration**: Merge all tracks into one line, separated by slashes.
- **File Name Pattern**: Define the naming pattern for exported lyric files.
- **Save Location**: Choose the folder where exported lyric files are saved.
