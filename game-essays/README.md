# 关泽霖的游戏写作

| 展示位置 | 文章 | 页面 |
| --- | --- | --- |
| 首屏推荐 · 作品索引 01 | 我最近喜欢的那款恐怖游戏叫什么来着？ | [horror-games.html](./horror-games.html) |
| 作品索引 02 | 我在星露谷过了两次同一个早晨 | [stardew-valley.html](./stardew-valley.html) |

这两篇独立的 HTML 文章分别采用黑色极简版和春日版。正文、图片和字体都在各自的 HTML 文件中。单独保存文章后即可阅读。

## 首页与原站

- [index.html](./index.html) 包含推荐入口、游戏写作筛选和十组作品的首屏内容。
- [writing-fe4b7567ea.js](./writing-fe4b7567ea.js) 负责首页交互、作品顺序与文章链接。首页的样式写在 HTML 的 style 标签内。
- 两张以 `-cover.jpg` 结尾的图片用于作品卡片和社交分享。
- [archive.html](./archive.html) 和 [pegboard.html](./pegboard.html) 保留原有的档案柜与展示页。

本目录以 2026 年 11 月 26 日版作品集的公开静态页面为基础。首页从网站根路径引用 `_next`、`assets` 和 `media`。仓库根目录的早期项目保留原样。

## 媒体范围

原站的纪录片、播客和新闻视频保留原有相对路径。[影音清单](./media-manifest.json) 记录线上资源的路径、大小和 SHA-256 校验值，不重复收录音视频文件。两篇游戏文章不依赖这些音视频。

本次仅保存代码，不更改线上网站。
