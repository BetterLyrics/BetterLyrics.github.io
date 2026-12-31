# [Integration](betterlyrics://settings/playbacklib/integration)

Connect BetterLyrics to external third-party services and define API credentials.

## :icon[LastFM] Last.fm
- **Authenticate / Unauthorize**: Grant or revoke BetterLyrics access to your Last.fm account (authorization is completed in your browser).
- **API credentials**:
  - **Built-in key (upload only)**: The default mode. Uses a bundled key to upload scrobbles; reading your profile and Last.fm album art search are unavailable.
  - **My own Pro key**: Enter your own Last.fm API Key and Shared Secret to enable user info and Last.fm album art search. Reading user info and album art requires a Last.fm Pro key.
- **Profile Info**: Displays your username, total playcount, and registration date once connected (available with a Pro key; use the refresh button to update).

## :icon[ListenBrainz] ListenBrainz
- **Token**: Paste your ListenBrainz user token and click the save button to connect. The **Username** field shows the connected account once linked.
- **Disconnect**: Removes the stored token.
- Per-playback-source toggles are available in [Playback Source](/docs/settings/playback-source-and-lyrics-processing/playback-source).

## :icon[Discord] Discord
- **Discord Rich Presence**: Displays your current Discord username when the connection is active.
- **Album Art Source**: Choose where the album art thumbnail displayed in your Discord status should be fetched from (None, iTunes, KuGou, Last.fm).

## Custom Databases
- **amll-ttml-db**: Input a custom base URL and save to connect to an external AMLL (Apple Music Lossless) TTML lyrics database.
- **Apple Music Media-User-Token**: Input your personal Apple Music token and save to fetch official synced lyrics directly from Apple's servers. *Use at your own risk.*

## Apple Music Media-User-Token Extraction

- Open the [Apple Music website](https://music.apple.com/).
- Log in to your account.
- Open the Developer Tools window (F12).
- In the Developer Tools window, first locate the `Application` tab, then locate and expand the `Cookie` in the left panel, and choose `https://music.apple.com`.
- Type `media-user-token` in the filter bar, and copy its value.
- Open BetterLyrics and go to [Settings → Playback Source and Lyrics Processing → Integration](betterlyrics://settings/playbacklib/integration).
- Input the copied value into the `Apple Music media-user-token` setting, then click the <AppIcon name="Checkmark" /> accept icon on the right.
