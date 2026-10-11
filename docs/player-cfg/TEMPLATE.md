# Player Config Doc Template

> Player Description[^1]

## Setup Guide

**No configuration required**. This player natively supports System Media Transport Controls (SMTC). Simply start playback to use. (Optional)

### Basic Setup (Optional)

### Precise Matching (Optional)

### Specialized Optimizations (Optional)

### Known Limitation (Optional)

> [!WARNING]
> **Disclaimer** (Optional)
>
> ...

[^1]: [Player Description Source](https://the.source/that.you.cite.from)

---

### How to display this doc on the sidebar:

Open `.vitepress/config.mts` in the repository root and add your entry to the corresponding group in `locales.root.themeConfig.sidebar`. See the example below:

```ts
{
  "text": "Your Player Name <span class=\"VPBadge info\" style=\"margin-left:6px;transform:translateY(-2px);\">Config</span>",
  "link": "/docs/player-cfg/your-player-file"
}
```

*Notes:*

- *The `link` is the page path without the `.md` extension.*
- *Badges are optional HTML `<span>`s appended to `text`. Common ones are `VPBadge info` (blue, e.g. `Config`) and `VPBadge warning` (yellow, e.g. `Limited`).*
- *If the Chinese page exists, add the same entry (with a `/zh-cn/docs/player-cfg/...` link) to `locales['zh-cn'].themeConfig.sidebar` as well.*