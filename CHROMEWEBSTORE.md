# Chrome Web Store Listing: SnapCard

> Last Updated: 2026-12-26
> Store Item ID: `lafmgemlagganbgomcopikckfaaehfeh`
> Store URL: https://chromewebstore.google.com/detail/snapcard/lafmgemlagganbgomcopikckfaaehfeh
> Developer Console Package Upload URL: https://chrome.google.com/webstore/devconsole/c8fb671c-983e-4c9f-b4e5-21f6c902da24/lafmgemlagganbgomcopikckfaaehfeh/edit/package

## Store Listing (简体中文 · 中文商店详情直接整段复制粘贴)

**Extension Name**
SnapCard

**Short Description**
一键把 X 推文变成分享卡片

**Detailed Description**
```text
SnapCard，一键把 X（推特）上的任意一条推文或 X 长文变成干净好看的分享卡片。

刷到有价值的内容想转发到微信群、朋友圈、小红书或者做笔记存档时，直接截屏往往带着杂乱的网页边框和广告，时间线上的图片还经常被裁掉一半。装上 SnapCard 之后，每条推文右下角的书签和分享按钮旁边都会多出一个小相机图标，点一下就能生成排版清爽的高清卡片。

核心功能：

1. 完整适配最新改版后的 X 网页端：不管是首页时间线、博主主页、评论回复，还是 X 长文（Article），点一下右下角相机图标就能秒出卡片；就算时间线上只显示「8小时」，卡片也能自动还原出精确到分钟的发布时间。

2. 三种卡片样式自动记忆：支持纯净白色、质感深炭灰暗色、以及带立体柔和阴影的壁纸模式。壁纸模式内置 7 张原创渐变背景，也支持上传最多 6 张你自己的背景图片；卡片本体的底色（白或黑）、透明度（30% 到 100%）以及外框边距（紧凑、适中、宽松三档）都可以自由调节，轻松做出你自己的专属卡片风格。

3. 一键中英双向翻译：自动识别推文语言，外语推文一键翻成中文，中文推文也能一键翻成英文（连 X 长文的标题和导语摘要也会同步翻译），卡片正文只保留干净好读的译文。

4. 配图完整不裁切：单张长截图按原始比例完整呈现，两张图并排自动等高对齐，三张及以上配图还支持勾选「图片竖排」一张接一张完整排下来。

5. 灵活开关与极速导出：支持随时隐藏底部互动数据和发布时间；长卡片在弹窗内自动缩放预览，点击卡片即可 1:1 放大检查细节；做好后一键复制高清图片到剪贴板直接粘贴发送，或下载保存为 PNG 文件。

隐私与安全承诺：
SnapCard 完全在你的浏览器本地运行，只读取你当前正在浏览的页面内容。不需要登录账号，不需要填任何密钥，没有任何后台统计或数据上传。只有在你主动勾选「翻译」时，才会把当前这条推文文字发往谷歌公开翻译接口获取译文；你上传的自定义壁纸也只保存在你自己的电脑本地。
```

---

## Store Listing (English · 英文商店详情直接整段复制粘贴)

**Extension Name**
SnapCard

**Short Description**
Turn any post on X into a beautiful shareable card.

**Detailed Description**
```text
SnapCard turns any post or X Article on X (Twitter) into a clean, high-resolution shareable card right from your timeline.

Screenshots of raw web timelines often look cluttered, crop tall images, or hide the actual publish time behind relative labels like "8h". SnapCard adds a subtle camera icon right next to the bookmark and share buttons on every post so you can export a polished card in one click.

Key Features:

1. Built for the latest X web interface: Works seamlessly across timelines, post detail pages, replies, and X Articles (longform posts with cover image, headline, and excerpt). Even when the feed only displays relative times like "8h", SnapCard recovers the exact publish date and minute on your card.

2. Three customizable styles remembered automatically: Choose White, Charcoal Dark, or Wallpaper mode with soft layered shadows. Wallpaper mode includes 7 original gradient backdrops and lets you upload up to 6 of your own photos. Mix white or dark card surfaces, adjust card opacity from 30% to 100%, and switch between Compact, Medium, and Wide frame padding.

3. One-click bidirectional translation: Foreign-language posts translate into your language and Chinese posts translate into English (including X Article titles and excerpts), showing clean translated text on the card.

4. Full-ratio media without awkward cropping: Single images render in full without height clipping, two images align side by side at equal height, and posts with 3 or more images offer an optional vertical stack layout.

5. Clean controls and instant export: Hide engagement stats or dates whenever you want a minimal quote card. Long cards automatically fit the preview window and zoom to 1:1 on click. Copy the 2x retina PNG straight to your clipboard or download it as a file.

Privacy First:
SnapCard renders cards locally inside your browser from the page you are viewing. No account, no API keys, no analytics, and no tracking servers. Post text is sent to Google Translate only when you explicitly toggle translation on, and custom wallpapers stay stored locally on your own device.
```

**Category**
Social & Communication

**Single Purpose**
Converts posts on X (Twitter) into downloadable or clipboard-ready shareable image cards directly inside the browser.

**Primary Language**
English (with full Simplified Chinese localization)

## Graphics & Assets

| Asset | Dimensions | Status | Filename |
|-------|-----------|--------|----------|
| Store Icon | 128×128 PNG | Ready | `icons/icon128.png` |
| Screenshot 1 (ZH / EN) | 1280×800 | Ready | `docs/store-screenshots/01-hero-showcase.png` / `docs/store-screenshots-en/01-hero-showcase-en.png` |
| Screenshot 2 (ZH / EN) | 1280×800 | Ready | `docs/store-screenshots/02-themes-and-glass.png` / `docs/store-screenshots-en/02-themes-and-glass-en.png` |
| Screenshot 3 (ZH / EN) | 1280×800 | Ready | `docs/store-screenshots/03-translate-clean.png` / `docs/store-screenshots-en/03-translate-clean-en.png` |
| Screenshot 4 (ZH / EN) | 1280×800 | Ready | `docs/store-screenshots/04-media-and-controls.png` / `docs/store-screenshots-en/04-media-and-controls-en.png` |

## Permissions Justification

| Permission | Type | Justification |
|------------|------|---------------|
| `storage` | permissions | Remembers the user's chosen card theme, opacity, padding preset, UI language, watermark toggle, and locally uploaded custom background images across sessions. |
| `https://x.com/*`, `https://twitter.com/*` | content_scripts | Displays the camera action button on X posts and reads the visible post content locally to build the preview card when clicked. |
| `https://pbs.twimg.com/*`, `https://video.twimg.com/*` | host_permissions | Fetches the post's own avatar, attached photos, and video poster frames so they can be inlined onto the local HTML5 canvas when exporting the PNG card. |
| `https://translate.googleapis.com/*` | host_permissions | Translates post text when the user explicitly toggles the Translate option inside the card preview modal. |

## Privacy & Data Use

**Does the extension collect user data?** No

- [x] Data is NOT sold to third parties
- [x] Data is NOT used for purposes unrelated to the extension's core functionality
- [x] Data is NOT used for creditworthiness or lending purposes

**Privacy Policy URL**
https://github.com/jedeeai/snapcard/blob/main/PRIVACY.md

## Version History

| Version | Date | Changes | Status |
|---------|------|---------|--------|
| `0.12.26` | 2026-12-26 | Full compatibility with the redesigned December 2026 X web interface, native X Article card rendering, Snowflake ID exact timestamp recovery, modal scroll containment and pill controls, popup version badge and store shortcut. Zero permission changes. | Ready to Submit |
| `0.11.22` | 2026-11-22 | Card visual polish: 36px default wallpaper padding with 3 presets, official X vector stat icons, charcoal dark theme `#111318`, layered shadows, two-row author header. | Published |
| `0.8.20` | 2026-08-20 | Initial Chrome Web Store release with bilingual UI and 7 original gradient wallpapers. | Published |
