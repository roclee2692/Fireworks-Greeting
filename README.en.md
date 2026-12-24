🌐 **Language / 语言**: [中文](README.md) | English | [Deutsch](README.de.md)

# 🎆 New Year Fireworks Greeting Website

An interactive New Year greeting built with HTML, CSS and JavaScript. Click the canvas to launch colorful fireworks.

## 🎆 Features

- Colorful particle fireworks (50 particles per canvas click) and color-changing title and hint
- Chinese and English interface, with Chinese as the initial language
- Layout, font sizes, canvas size and bottom spacing adapted to viewport width
- Single-file implementation without a build step, backend or third-party runtime dependencies

## 🚀 Try it online

- **GitHub Pages**: [Open the fireworks greeting](https://roclee2692.github.io/Fireworks-Greeting/).
- During this documentation review, the live page displayed the year's greeting in both languages. Desktop Chrome confirmed language switching and fireworks after a canvas click. Other devices, browsers and the exact deployed commit were not verified.

### 📜 Deployment history

- The original README records a Cloudflare Pages deployment on June 4, 2025 (historical URL: https://97842b04.project-29i.pages.dev).
- The original custom domain, `roclee9999.us.kg`, was reported expired. Neither historical address was rechecked; their current availability is unknown.

## 📝 Usage

1. Open [index.html](index.html) directly in a Canvas-capable browser, or visit the online page.
2. Click the black canvas area to launch fireworks.
3. Select 中文 or English at the top to switch greeting text.

## 📱 Responsive layout

| Viewport width | Canvas title | Canvas hint |
| --- | ---: | ---: |
| ≤ 480 px | 36 px | 18 px |
| 481–768 px | 48 px | 24 px |
| > 768 px | 72 px | 36 px |

At widths up to 768 px, the header uses a vertical layout; canvas dimensions are recalculated on resize. The source includes responsive rules, but does not guarantee identical appearance across all devices or browser toolbars.

## 🛠️ Tech stack

HTML5 · CSS3 · JavaScript · Canvas 2D API

## 📦 Deployment

The [GitHub Pages deployment workflow](.github/workflows/deploy.yml) is configured to publish the full repository directory on pushes to main. The repository must be configured to use GitHub Actions as its Pages source. The static page can also be hosted on services such as Cloudflare Pages, Vercel or Netlify; custom domains require separate configuration.

### 🤖 Annual year-update workflow

The [annual workflow](.github/workflows/auto-update-year.yml) defines a cron for January 1 at 00:00 UTC (08:00 China Standard Time), plus a manual dispatch option. It reads the runtime year, attempts to replace the previous year's digits in `index.html`, `README.md` and `README.en.md`, and commits changes. The German README uses year-neutral text.

**This is a configured update mechanism, not a demonstrated successful annual update.**

- The page embeds static year strings; they do not change with the visitor's local time.
- The workflow includes `commit-message: write`, which is not listed in the [supported GitHub Actions permissions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions) and may prevent execution.
- According to [GitHub's workflow triggering rules](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow), a push made using the default `GITHUB_TOKEN` generally does not trigger another workflow. A successful annual commit therefore does not guarantee a Pages deployment.
- The Actions API returned no historical runs at review time. The next annual update should be verified separately in the annual job, main source and live page. No manual dispatch was performed.

## 📄 License

[MIT License](LICENSE)

## 🎉 Wishes

May your new year be as brilliant as fireworks, with every dream shining brightly!
