<p align="center">
  <a href="https://rock-ttml.github.io/ttml-editor/"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/logo-rounded.svg?v=2" alt="TTML Editor Logo" width="88" /></a>
</p>

<h1 align="center">TTML Editor</h1>

<p align="center">在浏览器中编辑逐字歌词<br>注音 · 翻译 · 打轴 · 分享图 · 一键贡献</p>

<p align="center">
  <a href="https://rock-ttml.github.io/ttml-editor/"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-online.svg" alt="在线使用" height="30" /></a>
  <a href="https://github.com/rock-ttml/ttml-lyrics"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-lyrics.svg" alt="歌词库" height="30" /></a>
  <a href="https://github.com/rock-ttml/ttml-lexicon"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-lexicon.svg" alt="词库" height="30" /></a>
  <a href="https://rock-ttml.github.io/ttml-lexicon/"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-lexicon-web.svg" alt="词库网页" height="30" /></a>
  <a href="https://modelscope.cn/studios/rockdev2003/ttml-editor"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-mirror.svg" alt="大陆镜像" height="30" /></a>
  <a href="https://ttml-editor-e07.pages.dev"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-cloudflare.svg" alt="Cloudflare 海外入口" title="Cloudflare 海外入口，大陆直连不保证" height="30" /></a>
  <a href="https://rock-ttml.github.io/ttml-editor/notice.html"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-notice.svg" alt="使用须知" height="30" /></a>
  <a href="https://github.com/rock-ttml/ttml-editor/releases/latest"><img src="https://raw.githubusercontent.com/rock-ttml/.github/main/assets/nav-release.svg" alt="最新版 v4.0.0" height="30" /></a>
</p>

无需安装，打开即用。大陆免 VPN 可走[大陆镜像（魔搭）](https://modelscope.cn/studios/rockdev2003/ttml-editor)（手动上传版，可能晚于最新版）；[Cloudflare 入口](https://ttml-editor-e07.pages.dev)为海外入口，大陆直连不保证。

## 功能

- **逐字打轴**：每字独立对齐，背景歌词单独成行
- **注音**：本地词库优先，大模型只补缺字，语言严格分开不串
- **翻译**：整行语义理解，译文贴合歌词
- **分享图**：自选行数与风格，一键出图
- **一键贡献**：GitHub 登录提 PR，审核合并后自动发布
- **AI 学习词库**：方言与国际语言注音，每日自动升级
- **单文件**：零框架，一个 HTML 也能离线用

## 产品

| 项目 | 入口 |
| --- | --- |
| **TTML Editor** 逐字歌词编辑器 | [在线使用](https://rock-ttml.github.io/ttml-editor/) · [大陆镜像](https://modelscope.cn/studios/rockdev2003/ttml-editor) · [Cloudflare](https://ttml-editor-e07.pages.dev)（海外） · [源代码](https://github.com/rock-ttml/ttml-editor) |
| **TTML Lyrics** 社区逐字歌词库 | [浏览歌词库](https://github.com/rock-ttml/ttml-lyrics) |
| **TTML Lexicon** AI 学习词库 | [浏览词库](https://github.com/rock-ttml/ttml-lexicon) · [词库网页](https://rock-ttml.github.io/ttml-lexicon/) · [大陆镜像](https://modelscope.cn/studios/rockdev2003/ttml-lexicon) · [Cloudflare](https://ttml-lexicon.pages.dev)（海外） |
| **TTML GitHub Login** 登录服务 | [查看仓库](https://github.com/rock-ttml/ttml-github-login) |

## 快速开始

1. 打开 [TTML Editor](https://rock-ttml.github.io/ttml-editor/)，导入歌词或粘贴文本。
2. 打轴、生成注音与翻译，实时预览。
3. 导出 TTML，或一键贡献提交审核。

<details>
<summary>代码一眼看懂</summary>

每个字是一个带时间的 `span`，注音与原文逐段对齐：

```xml
<p begin="00:12.340" end="00:15.120" ttm:agent="v1">
  <span begin="00:12.340" end="00:12.820">忘</span><span begin="00:12.820" end="00:13.260">れ</span><span begin="00:13.260" end="00:13.700">た</span>
  <span ttm:role="x-roman" xml:lang="ja-Latn">wa su re ta</span>
  <span ttm:role="x-translation" xml:lang="zh">遗忘的</span>
</p>
```

</details>

## 反馈

- 问题与建议：[提交 Issue](https://github.com/rock-ttml/ttml-editor/issues)
- 歌词补充：工具里一键贡献，或到 [TTML Lyrics](https://github.com/rock-ttml/ttml-lyrics) 提 PR
- 词条纠错：到 [TTML Lexicon](https://github.com/rock-ttml/ttml-lexicon) 提 Issue
- 编辑器、歌词库与词库以 AGPL-3.0 开源

---

<sub>© 2026 TTML Editor · 运营者：Rock · 鸣谢 LunaBeat、amll</sub>
