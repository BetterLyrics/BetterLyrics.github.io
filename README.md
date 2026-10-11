# BetterLyrics Documentation

The official documentation site for [BetterLyrics](https://github.com/jayfunc/BetterLyrics) — an elegant and deeply customizable lyrics visualizer & versatile music player built with WinUI3/Win2D.

This site is built with [VitePress](https://vitepress.dev/) and published to GitHub Pages at [https://betterlyrics.github.io](https://betterlyrics.github.io).

It ships in two locales:

- **English** (root) — `index.md`, `docs/`
- **简体中文** (`/zh-cn/`) — `zh-cn/index.md`, `zh-cn/docs/`

## Local Development

Requirements: Node.js 18+ (Node 22 is what CI uses).

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the local dev server:
   ```bash
   npm run dev
   ```
3. Open `http://localhost:5173` (or the port printed in the terminal) in your browser.

Other available scripts:

| Script | Description |
| --- | --- |
| `npm run dev` / `npm run docs:dev` | Start the VitePress dev server with hot reload |
| `npm run build` / `npm run docs:build` | Build the static site into `.vitepress/dist` |
| `npm run docs:preview` | Preview the production build locally |

## Project Structure

```
.
├── index.md                 # English home page (hero + feature cards)
├── docs/                    # English documentation (Markdown)
├── zh-cn/                   # Chinese locale: home page + full docs mirror
│   ├── index.md
│   └── docs/
├── public/                  # Static assets copied to the site root
│   ├── favicon.ico
│   └── res/                 # Screenshots/resources referenced by the docs
├── .vitepress/
│   ├── config.mts           # Site config: nav, sidebar, locales, search, edit links
│   └── theme/               # Custom theme layered on the default VitePress theme
│       ├── index.ts         # Theme entry (extends default theme, route-change hook)
│       ├── Layout.vue       # View Transitions based dark-mode toggle
│       ├── NotFound.vue     # Custom 404 page
│       └── custom.css       # Custom styles (link cards, dark mode, search tweaks)
├── .github/workflows/
│   └── deploy.yml           # Builds and deploys to GitHub Pages on push
└── package.json             # Dependencies and NPM scripts
```

## Documentation Conventions

- Every navigation entry lives in `.vitepress/config.mts` (`locales.<lang>.themeConfig.sidebar`). Adding a Markdown file alone will **not** put it on the sidebar — register it there for both locales.
- Player setup guides follow `docs/player-cfg/TEMPLATE.md` (and its `zh-cn` counterpart). It demonstrates the heading structure, footnote citations, and callouts used across the docs.
- Markdown footnotes are enabled via [`markdown-it-footnote`](https://github.com/markdown-it/markdown-it-footnote), and GitHub-style alerts (`> [!WARNING]`) are used for disclaimers.
- Local search, "Edit this page on GitHub" links, and the last-updated timestamp are all configured in `.vitepress/config.mts`.

### Adding a Page

1. Create your `.md` file under `docs/` (English) and/or `zh-cn/docs/` (Chinese).
2. Add the entry to the matching sidebar group in `.vitepress/config.mts`.
3. If the dev server is running, the page updates automatically.

## Deployment

`.github/workflows/deploy.yml` deploys the site automatically:

1. Triggers on every push to `main` / `master` (or manual dispatch).
2. Checks out the repo with full history (required by VitePress's `lastUpdated`), sets up Node 22, and runs `npm ci`.
3. Runs `npm run build` and uploads `.vitepress/dist` as a GitHub Pages artifact, which a second `deploy` job publishes.

## Contributing

Issues and pull requests are welcome at [BetterLyrics/BetterLyrics.github.io](https://github.com/BetterLyrics/BetterLyrics.github.io). For bugs and feature requests about the app itself, please use [jayfunc/BetterLyrics](https://github.com/jayfunc/BetterLyrics/issues).

Community: [Discord](https://discord.gg/5yAQPnyCKv) · [Telegram](https://t.me/+svhSLZ7awPsxNGY1) · QQ Group `1054700388` / `1076554669` · [QQ Channel](https://pd.qq.com/s/1u1ntkyzr?b=9)

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
