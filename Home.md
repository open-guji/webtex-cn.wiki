# WebTeX-CN Wiki

Welcome to the **WebTeX-CN** wiki!

## 什么是 WebTeX-CN？

**WebTeX-CN** 是一个纯前端 JavaScript 工具，旨在将 [luatex-cn](https://github.com/open-guji/luatex-cn) 古籍竖排 TeX 文件转换为 HTML+CSS 网页展示。

它接收与 `luatex-cn` 兼容的 `.tex` 输入文件，解析其中的命令和内容，并在浏览器中生成具有高度还原度的竖排古籍排版页面。

### 与 luatex-cn 的联系

`WebTeX-CN` 与 `luatex-cn` 项目紧密相关：
- **输入兼容**：直接支持 `luatex-cn` 的命令体系（如 `\夹注`, `\侧批`, `\抬头` 等）。
- **目标一致**：追求古籍排版的竖排美学。
- **差异补充**：`luatex-cn` 侧重于通过 LuaTeX 引擎生成像素级精确的 PDF 文档；而 `WebTeX-CN` 侧重于在现代浏览器中通过 HTML/CSS 快速展示，适用于数字化古籍的在线阅读和检索。

## 核心目标

- **网页展示**：通过 CSS `writing-mode: vertical-rl` 实现原生竖排。
- **大致还原**：大致呈现古籍排版效果，不追求像素级精确。
- **模板化**：支持通过 CSS 模板灵活切换样式（如四库全书风格、红楼梦风格等）。
- **零后端依赖**：全部处理在浏览器端完成。

## 导航

- [[Architecture|项目架构设计]]
- [[TeX-Parser-Design|TeX 解析器设计]]
- [[HTML-CSS-Layout|HTML/CSS 布局策略]]
- [[Template-System|CSS 模板系统]]
- [[Command-Reference|TeX 命令参考手册]]
- [[Implementation-Roadmap|实现路线图]]
