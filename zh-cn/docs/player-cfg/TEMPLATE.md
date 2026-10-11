# 播放器配置文档模板

> 播放器简介[^1]

## 适配说明

**无需配置**。该播放器原生支持系统媒体协议（SMTC），直接播放即可使用。（可选）

### 基础设置（可选）

### 精准匹配（可选）

### 专项优化（可选）

### 已知限制（可选）

> [!WARNING]
> **免责声明**（可选）
>
> ...

[^1]: [播放器简介引用源](https://the.source/that.you.cite.from)

---

### 如何在侧边栏显示该文档：

打开仓库根目录的 `.vitepress/config.mts`，参考下述示例将其添加到 `locales['zh-cn'].themeConfig.sidebar` 对应的分组中：

```ts
{
  "text": "你的播放器名称 <span class=\"VPBadge info\" style=\"margin-left:6px;transform:translateY(-2px);\">Config</span>",
  "link": "/zh-cn/docs/player-cfg/your-player-file"
}
```

*提示：*

- *`link` 为页面路径，不带 `.md` 扩展名。*
- *徽章为可选，是在 `text` 末尾拼接的 HTML `<span>`。常用 `VPBadge info`（蓝色，如 `Config`）与 `VPBadge warning`（黄色，如 `Limited`）。*
- *如已有英文页面，请在 `locales.root.themeConfig.sidebar` 中同步添加对应条目（`link` 使用 `/docs/player-cfg/...`）。*