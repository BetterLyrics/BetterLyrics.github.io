# Windows Media Player (Legacy)

> [Windows Media Player](https://en.wikipedia.org/wiki/Windows_Media_Player) (WMP, officially Windows Media Player Legacy since Windows 11 to distinguish it from its successor) is the first media player and media library application that Microsoft developed to play audio and video on personal computers. It has been a component of the Microsoft Windows operating system, including Windows 9x, Windows NT, Pocket PC, and Windows Mobile. Microsoft also released editions of Windows Media Player for classic Mac OS, Mac OS X, and Solaris, but has since discontinued them.[^1]

Looking for the new player? See [Media Player](/docs/player-cfg/media-player).

## Setup Guide

**Configuration required**.

Legacy Windows Media Player (`wmplayer.exe`) does not publish an SMTC session, so it cannot be detected out of the box. Install the [WMP SMTC Bridge](https://github.com/jayfunc/WmpSmtcBridge) plug-in to bridge its playback state to SMTC:

1. Download the latest release and extract the ZIP.
2. Fully exit Windows Media Player, including any tray or background instance.
3. Run `install.cmd` (English) or `install.zh-CN.cmd` (Chinese), and confirm the UAC prompt.
4. Start Windows Media Player. The plug-in loads automatically. If nothing shows up, press `Ctrl+M` to open the menu, then go to Tools → Options → Plug-ins and make sure "WMP SMTC Bridge" is present and enabled.

Both 64-bit and 32-bit WMP are supported on Windows 10/11.

### Known Limitation

Playback position is synchronized by 500 ms polling, so the timeline may lag slightly.

[^1]: [Wikipedia](https://en.wikipedia.org/wiki/Windows_Media_Player)
