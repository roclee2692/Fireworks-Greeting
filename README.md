🌐 **Language / 语言**: [English](README.en.md) | 中文

# 🎆 新年快乐烟花祝福网站

一个炫彩烟花效果的新年祝福网站，点击屏幕即可发射烟花！

## 🎆 功能特性

- ✨ 绚烂的彩色烟花效果
- 🎨 炫彩变色文字
- 🖱️ 交互式点击发射烟花
- 📱 响应式设计，支持各种屏幕尺寸
- 🎯 简洁轻量级实现

## 🚀 在线体验

### 📍 当前访问方式
- **GitHub Pages**（推荐）：[https://roclee2692.github.io/Fireworks-Greeting/](https://roclee2692.github.io/Fireworks-Greeting/)
  - ✅ 永久免费，实时部署
  - 🤖 支持年份自动更新

### 📜 部署历史（商业域名展示）
- **Cloudflare Pages部署** (2025年6月4日)
  - 平台: Cloudflare Pages
  - 部署URL: https://97842b04.project-29i.pages.dev
  - 状态: ✅ 部署成功
  - 说明: 商业级静态网站托管服务展示

- **原始自定义域名**：`https://roclee9999.us.kg/` 
  - ⚠️ 已过期（免费域名仅有效期1年）
  - 💡 证明了自定义域名部署的经验（涉及DNS配置、参数调整等）

## 📝 使用方法

1. 直接在浏览器中打开 `index.html` 文件
2. 点击屏幕任意位置即可发射烟花
3. 欣赏炫彩文字和烟花效果

## 🛠️ 技术栈

- HTML5
- CSS3
- JavaScript (Canvas API)

## 📦 部署方案

### GitHub Pages（推荐 ⭐）
最简单的方案，完全免费且永久：

1. 将代码推送到 GitHub 仓库
2. 进入仓库设置 → Pages
3. 选择主分支作为部署源
4. 等待部署完成，即可通过 `username.github.io/Fireworks-Greeting` 访问

### 🤖 年份自动更新功能
项目配置了GitHub Actions自动更新工作流：

**工作原理：**
- ⏰ 每年1月1日 00:00 UTC自动执行
- 🔄 自动检测当前年份
- ✏️ 自动将上一年的年份替换为当前年份
- 📄 更新所有包含年份的文件（index.html、README等）
- 📤 自动提交和推送更改到GitHub
- 🌐 网页内容自动同步更新

**示例流程：**
```
2026年1月1日 → GitHub Actions执行 → 2025 → 2026 → 自动提交 → 网页更新
```

**手动测试方法：**
访问 Actions标签，找到 "Auto Update Year on New Year" workflow，点击"Run workflow"即可立即执行

### 自定义域名部署（需付费）
- 需要购买域名
- 配置DNS解析和GitHub Pages设置
- 需要调整各种参数确保正确映射
- 本项目曾部署过自定义域名 `roclee9999.us.kg`（作为部署经验的证明）

### 其他托管平台
- Cloudflare Pages
- Vercel
- Netlify

### 关于域名
- **GitHub Pages 的免费域名** (`username.github.io`) - 永久免费且稳定
- **免费临时域名**（如.us.kg） - 需要续费，通常仅有1年有效期
- **自定义付费域名** - 需要购买，价格通常为 $8-15 /年

## 📄 许可证

MIT License - 详见 LICENSE 文件

## 🎉 祝福语

"愿你在2026年里，生活如烟花般绚烂，每一个梦想都能绽放光彩，新年快乐！"

---

**作者**: roclee2692  
**最后更新**: 2025年
