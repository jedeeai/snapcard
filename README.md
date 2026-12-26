# SnapCard（中文）

由 [X榜单](https://xbangdan.com) 出品 · 追踪 X 中文圈优质账号的公开榜单

一键把 X（推特）上的任意一条推文变成干净好看的分享卡片。

**直接安装（推荐）**：[Chrome 应用商店直达安装](https://chromewebstore.google.com/detail/snapcard/lafmgemlagganbgomcopikckfaaehfeh)

![主视觉预览](docs/store-screenshots/01-hero-showcase.png)

## 功能

- 在每条推文的互动栏（书签、分享按钮旁边）加一个小相机图标，完整兼容 2026 年底改版后的新版 X（x.com）网页端界面
- 点一下生成卡片：头像、昵称、用户名、精确到分钟的发布时间（时间线仅显示「8小时」也能自动还原完整年月日时分）、正文、配图、官方矢量互动图标与数据
- 原生支持 X 长文（Article）一键转分享卡片：自动提取长文封面头图、标题与导语摘要，开启翻译时同步翻译标题与导语
- 三种卡片样式：白色、深炭灰暗色、壁纸（卡片居中放在背景图上，带柔和立体阴影），所有偏好自动记住
- 壁纸样式内置 7 张原创渐变背景，也支持上传自己的图片（最多 6 张）。喜欢 macOS 官方壁纸的用户可以自行去苹果官网下载，再用「上传背景」用上（插件本身不内置任何苹果版权素材）
- 壁纸样式下卡片本体可以选白色或深炭灰黑色，透明度 30% 到 100% 随意调，外框边距支持紧凑（24px）／适中（36px，默认）／宽松（56px）三档切换；配上自己的背景图，每个人做出来的卡片都独一无二
- 一键中英双向翻译（谷歌翻译），方向自动识别：外语推文翻成中文，中文推文翻成英文，卡片正文只显示译文，干净好读
- 图片完整显示：单图按原始比例全显不裁切，双图并排自动等高，三张以上可开「图片竖排」一张接一张排下来
- 支持隐藏互动数据和时间，只留内容本身；长卡片预览自动适配窗口，点击可放大查看原图
- 界面语言自动跟随浏览器，弹窗右上角也能手动一键切换中文／English
- 支持下载 PNG，或直接复制图片到剪贴板
- 可选在卡片右下角显示 SnapCard 署名水印，默认关闭，插件弹窗里可以打开
- 数据全部从页面读取，不需要登录、不需要 API Key、不做任何追踪
- 零第三方依赖，无需构建

## 效果预览

| 三种样式与壁纸半透明 | 一键中英双向翻译 |
| :---: | :---: |
| ![三种样式与壁纸半透明](docs/store-screenshots/02-themes-and-glass.png) | ![一键中英双向翻译](docs/store-screenshots/03-translate-clean.png) |

![配图完整比例与开关控制](docs/store-screenshots/04-media-and-controls.png)

## 安装

### 方式一：Chrome 应用商店一键安装（推荐）

打开 [SnapCard Chrome 应用商店页面](https://chromewebstore.google.com/detail/snapcard/lafmgemlagganbgomcopikckfaaehfeh)，点「添加至 Chrome」即可自动安装并接收后续更新。

### 方式二：手动加载本地版本（开源免商店安装）

不会用 git 的朋友，去 [Releases](https://github.com/jedeeai/snapcard/releases) 下载最新的 zip 解压，从下面第 2 步开始。

1. 下载或克隆本仓库。
2. 打开 Chrome 的 `chrome://extensions`。
3. 打开右上角「开发者模式」。
4. 点「加载已解压的扩展程序」，选择本项目文件夹。
5. 打开 x.com 或 twitter.com，推文互动栏就会出现相机图标。

## 使用方法

1. 点推文上的相机图标。
2. 弹出预览窗口，能看到生成的卡片。
3. 选一个样式：白色／黑色／壁纸。壁纸样式下点「更多壁纸」展开全部内置背景，也可以上传自己的图片当背景（最多 6 张，可删除）；还能给卡片本体选白色或黑色，并用滑块调卡片透明度。
4. 勾选「翻译」，卡片正文换成译文：外语推文自动翻成中文，中文推文自动翻成英文。
5. 点「复制图片」把图片复制到剪贴板，或点「下载 PNG」保存文件。

被折叠（「显示更多」）的推文只能抓到可见部分，弹窗会提示先点开推文全文再生成。

## 隐私

SnapCard 只读取当前页面的 DOM，不收集、不存储、不上传任何数据。

- 卡片生成完全在你的浏览器本地完成。
- 图片直接从 `pbs.twimg.com` / `video.twimg.com` 加载；如果直接加载失败，会走插件自己的后台脚本代理下载（依然只是去拿图片本身，不涉及第三方服务器）。
- 如果你打开了翻译功能，推文正文会发送给谷歌的公开翻译接口（`translate.googleapis.com`）获取译文；只有你主动点「翻译」才会发生这件事，不会发送其他任何内容。
- 没有数据统计、没有账号系统、没有第三方服务器。
- 壁纸样式如果你上传了自定义背景图，会压缩后存在本地（`chrome.storage.local`），只留在你自己电脑上，不会上传到任何地方。

## License

MIT，见 [LICENSE](LICENSE)。

---

# SnapCard

Built by [X榜单 (xbangdan.com)](https://xbangdan.com) · a public leaderboard tracking
quality accounts in the Chinese-language X community.

Turn any post on X (Twitter) into a clean, shareable card right from your timeline.

**Install (Recommended)**: [Chrome Web Store](https://chromewebstore.google.com/detail/snapcard/lafmgemlagganbgomcopikckfaaehfeh)

![SnapCard Hero Showcase](docs/store-screenshots-en/01-hero-showcase-en.png)

## Features

- Adds a small camera icon to every post's action bar (right beside bookmark/share), fully compatible with the redesigned X (x.com) web interface
- One click generates a clean card with the 400px high-res avatar, name, handle, exact minute-accurate timestamp (even when the timeline only displays relative times like "8h"), text, images, and official X-style vector stat icons
- Native support for X Articles (longform posts): automatically renders the 5:2 cover image, headline, and excerpt onto the card, with full translation support
- Three card styles: White, Charcoal Dark (`#111318`), and Wallpaper (card centered on a background photo with layered soft shadows), remembered automatically
- Wallpaper mode ships with 7 built-in original gradient backgrounds, or upload up to 6 of your own photos. If you prefer official macOS wallpapers, download them yourself from Apple's site and add them via "Upload background" (the extension itself ships no Apple-copyrighted assets)
- In Wallpaper mode the card itself can be white or dark, with adjustable background opacity (30% to 100%) and three frame padding presets (Compact 24px / Medium 36px / Wide 56px)
- One-click bidirectional translation (via Google Translate): foreign-language posts translate into your language, Chinese posts translate into English, showing clean translated text on the card
- Full-ratio media layout: single images display without cropping, two images align side by side at equal height, and 3+ images get an optional vertical-stack mode
- Optionally hide engagement stats and timestamps; long cards auto-fit the preview window and click to zoom at full size
- UI follows your browser language automatically (English / Simplified Chinese), with a manual 中/EN toggle in the preview header
- Download as PNG, or copy the rendered image straight to your clipboard
- Optional "SnapCard" watermark in the corner of the card, off by default, toggleable in the popup
- Everything is read locally from the page you are viewing: no login, no API keys, no tracking
- Zero third-party dependencies, no build step

## Screenshots

| Styles, Glass Opacity & Padding | One-Click Bidirectional Translation |
| :---: | :---: |
| ![Styles and Opacity](docs/store-screenshots-en/02-themes-and-glass-en.png) | ![Translation](docs/store-screenshots-en/03-translate-clean-en.png) |

![Full-Ratio Media and Toggles](docs/store-screenshots-en/04-media-and-controls-en.png)

## Install

### Option 1: Chrome Web Store (Recommended)

Install directly from the [Chrome Web Store](https://chromewebstore.google.com/detail/snapcard/lafmgemlagganbgomcopikckfaaehfeh) for automatic updates.

### Option 2: Load Unpacked (Manual)

1. Download or clone this repository (or grab the latest ZIP from [Releases](https://github.com/jedeeai/snapcard/releases)).
2. Open `chrome://extensions` in Chrome.
3. Turn on "Developer mode" (top right).
4. Click "Load unpacked" and select this project's folder.
5. Open x.com or twitter.com and a camera icon will appear on every post's action bar.

## Usage

1. Click the camera icon on any tweet.
2. A preview modal opens with the generated card.
3. Pick a style — White, Dark, or Wallpaper. In Wallpaper mode you can expand the
   built-in background gallery or upload your own images (up to 6), choose a white or
   dark card, and adjust the card's background opacity with a slider.
4. Turn on the translate toggle to swap the card body for a translation — foreign-language
   posts go to Chinese, Chinese posts go to English.
5. Copy the rendered image to your clipboard, or download the card as a PNG.

Tweets that are truncated ("Show more") are only partially captured — the
modal will tell you to open the full tweet first.

## Privacy

SnapCard only reads the DOM of the page you're already looking at. It does
not collect, store, or transmit any of your data.

- Card generation happens entirely locally in your browser.
- Images are loaded directly from `pbs.twimg.com` / `video.twimg.com`, or, if
  that fails, proxied through the extension's own background worker (still
  never leaving your machine except to fetch the image itself).
- If you turn on translation, the tweet text is sent to Google's public
  translation endpoint (`translate.googleapis.com`) to get a translation.
  Nothing else is sent, and this only happens when you explicitly turn on
  translation.
- No analytics, no accounts, no third-party servers.
- A custom Wallpaper-mode background you upload is resized and stored locally
  (`chrome.storage.local`) on your own machine — it is never uploaded anywhere.

## License

MIT — see [LICENSE](LICENSE).
