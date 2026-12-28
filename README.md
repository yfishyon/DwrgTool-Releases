# 窥视者 APK Releases

本仓库仅用于发布「窥视者」APK，不包含源代码。最新版本请从 Releases 下载。

## 公告教程内容（guide.json）

APP 内「公告教程」专区通过 API `https://tool.070503.xyz/guide`（实际为 `https://tool.070503.xyz/guide`）读取本仓库根目录的 `guide.json`，图片放在仓库中（如 `guide/` 目录）并通过 `guide/icon.png` 相对路径引用即可。修改后约 1 分钟生效。

`guide.json` 示例：

```json
{
  "title": "公告教程",
  "items": [
    { "type": "text", "style": "heading", "text": "标题文字" },
    { "type": "text", "style": "body", "text": "正文文字，支持换行\n第二行" },
    { "type": "text", "style": "note", "text": "提示文字" },
    { "type": "image", "path": "guide/图片.png", "caption": "图片说明" },
    { "type": "image", "url": "https://example.com/a.png", "caption": "网络图片" },
    { "type": "divider" }
  ]
}
```

- `items` 按数组顺序从上到下显示，可以任意混排文字和图片。
- 文字 `style`：`title` / `heading` / `subheading` / `body` / `note`，默认 `body`。
- 图片 `path` 是相对本仓库的路径（建议放在 `guide/` 下），也可以直接用 `url` 外链。
- 支持图片格式：png / jpg / jpeg / webp / gif。
