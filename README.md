🌐 **Language / 语言**: 中文 | [English](README.en.md) | [Deutsch](README.de.md)

# 🎆 新年快乐烟花祝福网站

一个纯 HTML、CSS 和 JavaScript 的交互式新年祝福页面，在 Canvas 上点击即可发射彩色烟花。

## 🎆 功能特性

- 彩色粒子烟花（每次画布点击生成 50 个粒子），标题和提示文字随时间变色
- 中英文界面切换，页面默认中文
- 根据视口宽度调整布局、字号、画布大小和底部间距
- 单文件实现，无需构建工具、后端或第三方运行时依赖

## 🚀 在线体验

- **GitHub Pages**：[打开烟花祝福页](https://roclee2692.github.io/Fireworks-Greeting/)。
- 本次文档核查时，线上页面显示当年的中英文祝福；桌面 Chrome 中已看到两种语言可切换，并在点击画布后显示烟花。未验证所有移动设备或浏览器，也未验证线上部署对应的提交。

### 📜 部署历史

- 原 README 记录曾于 2025 年 6 月 4 日部署至 Cloudflare Pages（历史地址：https://97842b04.project-29i.pages.dev）。
- 原自定义域名 `roclee9999.us.kg` 在原 README 中记录为已过期；两项历史地址均未重新验证，不能据此判断现有可用性。

## 📝 使用方法

1. 直接用支持 Canvas 的浏览器打开 [index.html](index.html)，或访问上面的在线页面。
2. 点击黑色画布区域发射烟花。
3. 选择顶部的中文或 English 按钮切换祝福文字。

## 📱 移动端适配

| 视口宽度 | Canvas 标题字号 | Canvas 提示字号 |
| --- | ---: | ---: |
| ≤ 480 px | 36 px | 18 px |
| 481–768 px | 48 px | 24 px |
| > 768 px | 72 px | 36 px |

不超过 768 px 时，页头采用纵向布局，画布尺寸在窗口缩放时重新计算。源码提供响应式规则，但不保证每台设备上的工具栏、内容高度和视觉效果都一致。

## 🛠️ 技术栈

HTML5 · CSS3 · JavaScript · Canvas 2D API

## 📦 部署方案

项目包含 [GitHub Pages 部署工作流](.github/workflows/deploy.yml)，配置为 main 分支 push 时发布整个仓库目录。使用该流程需要仓库正确配置 GitHub Pages 的 Actions 部署来源。静态页面也可由 Cloudflare Pages、Vercel 或 Netlify 等托管平台发布；自定义域名需另行配置。

### 🤖 年份更新工作流

[年度工作流](.github/workflows/auto-update-year.yml)配置了每年 1 月 1 日 00:00 UTC（北京时间 08:00）的 cron，以及手动触发入口。它读取运行时年份，尝试用文本替换更新 `index.html`、`README.md` 和 `README.en.md` 中上一年的数字，并提交变更；德文 README 采用不依赖具体年份的文字。

**注意：这是一项计划中的自动更新，不是已经证实运行成功的功能。**

- 页面年份是静态文本，不会随访问者本地时间自动改变。
- 当前工作流包含未列入 [GitHub Actions 支持的权限](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions) 的 `commit-message: write`，可能影响执行。
- GitHub 的 [工作流触发规则](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow)规定默认 `GITHUB_TOKEN` 导致的 push 通常不触发另一工作流，因此即使年度任务成功提交，也不能保证 Pages 部署随之执行。
- 本次核查时 Actions 未返回历史运行记录；下一次年度更新需分别检查年度任务、main 源码和线上页面。本次未手动触发任务。

## 📄 许可证

[MIT License](LICENSE)

## 🎉 祝福语

愿你新的一年，生活如烟花般绚烂，每一个梦想都能绽放光彩！
