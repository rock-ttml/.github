<p align="center">
  <a href="https://rock-ttml.github.io/ttml-editor/"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/logo-rounded.svg?v=2" alt="TTML Editor Logo" width="112" /></a>
</p>

<h1 align="center">TTML Editor</h1>

<p align="center"><strong>在浏览器中编辑逐字歌词。</strong><br>注音 · 翻译 · 打轴 · 分享图 · 一键贡献 · AI 学习词库</p>

<p align="center">
  <a href="https://rock-ttml.github.io/ttml-editor/"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-online.svg" alt="在线使用" height="30" /></a>
  <a href="https://github.com/rock-ttml/ttml-lyrics"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-lyrics.svg" alt="歌词库" height="30" /></a>
  <a href="https://github.com/rock-ttml/ttml-lexicon"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-lexicon.svg" alt="词库" height="30" /></a>
  <a href="https://modelscope.cn/studios/rockdev2003/ttml-editor"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-mirror.svg" alt="大陆镜像" height="30" /></a>
  <a href="https://rock-ttml.github.io/ttml-editor/notice.html"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-notice.svg" alt="使用须知" height="30" /></a>
  <a href="https://github.com/rock-ttml/ttml-editor/releases/latest"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-release.svg" alt="最新版 v4.0.0" height="30" /></a>
</p>

无需安装，打开浏览器即可导入或新建歌词：逐字对齐时间轴，生成注音与翻译，选几行歌词做成分享图，完成后一键贡献回歌词库。中国大陆免 VPN 可走[大陆镜像（魔搭）](https://modelscope.cn/studios/rockdev2003/ttml-editor)（手动上传版，可能晚于最新版）。

## 亮点

| | |
| --- | --- |
| **逐字打轴** | 每个字独立对齐时间，唱到哪里、亮到哪里；背景歌词单独成行打轴 |
| **注音标注** | 本地词库优先、大模型只补缺字；日语、韩语、粤语、吴语等语言严格分开，不串拼音 |
| **逐行翻译** | 整行语义理解，译文贴合歌词；背景译文去括号，紧贴背景歌词 |
| **分享图** | 自选最多 10 行、10 种风格含 Apple Music 风与 Spotify 风，超 5 行自动长图上下渐隐 |
| **一键贡献** | GitHub 登录后自动提 PR，人工审核通过后自动合并并发布到歌词库发行版，注音词条自动同步词库 |
| **AI 学习词库** | 中国方言与国际语言注音词库，每日自动抓包、自我升级，越用越准 |
| **单文件运行** | 原生 JavaScript、零框架，下载一个 HTML 也能离线打开编辑 |

## 产品

| 项目 | 做什么 | 入口 |
| --- | --- | --- |
| **TTML Editor** | 浏览器端逐字歌词编辑器：打轴、注音、翻译、分享图、贡献 | [在线使用](https://rock-ttml.github.io/ttml-editor/) · [大陆镜像（魔搭）](https://modelscope.cn/studios/rockdev2003/ttml-editor) · [源代码](https://github.com/rock-ttml/ttml-editor) |
| **TTML Lyrics** | 社区共同维护的逐字歌词库，带注音与翻译，可预览、可下载 | [浏览歌词库](https://github.com/rock-ttml/ttml-lyrics) |
| **TTML Lexicon** | AI 学习词库：中国方言 + 国际语言注音词库，每日抓包与自我升级 | [浏览词库](https://github.com/rock-ttml/ttml-lexicon) · [词库网页](https://rock-ttml.github.io/ttml-lexicon/) · [大陆镜像（魔搭）](https://modelscope.cn/studios/rockdev2003/ttml-lexicon) |
| **TTML GitHub Login** | 登录服务组件，支撑一键贡献的身份验证与 PR 提交 | [查看仓库](https://github.com/rock-ttml/ttml-github-login) |

## 快速开始

1. 打开 [TTML Editor](https://rock-ttml.github.io/ttml-editor/)，导入 TTML / LRC 等歌词文件，或粘贴纯文本新建。
2. 打轴、生成注音与翻译，在歌词板上实时预览逐字高亮。
3. 导出 TTML，或点「一键贡献」提交审核，合并后自动进入歌词库。

## 代码一眼看懂

逐字 TTML 里每个字是一个带时间的 `span`，注音与原文逐段一一对齐：

```xml
<p begin="00:12.340" end="00:15.120" ttm:agent="v1">
  <span begin="00:12.340" end="00:12.820">忘</span><span begin="00:12.820" end="00:13.260">れ</span><span begin="00:13.260" end="00:13.700">た</span>
  <span ttm:role="x-roman" xml:lang="ja-Latn">wa su re ta</span>
  <span ttm:role="x-translation" xml:lang="zh">遗忘的</span>
</p>
```

编辑器本体是零框架单文件，载入、生成、打轴、导出全在本机完成：

```js
const APP_VERSION = "v4.0.0A 预览版";   // 版号单一常量，页脚自动渲染
loadSong(file);                 // 元数据 + 内嵌 TTML 自动识别载入
await generateRomanization();   // 本地词库优先，大模型只补缺字
await generateTranslation();    // 整行语义翻译，残留外文复检
exportTTML();                   // 逐 span 对齐导出，或一键贡献提 PR
```

## 支持与反馈

- 使用问题与功能建议：[提交 Issue](https://github.com/rock-ttml/ttml-editor/issues)
- 歌词补充与修正：直接在工具里一键贡献，或到 [TTML Lyrics](https://github.com/rock-ttml/ttml-lyrics) 提 PR
- 编辑器、歌词库与词库以 AGPL-3.0 开源
- 词条纠错与补充：到 [TTML Lexicon](https://github.com/rock-ttml/ttml-lexicon) 提 Issue，或贡献歌词时自动同步

---

<sub>© 2026 TTML Editor · 运营者：Rock · 鸣谢 LunaBeat、amll</sub>
