# WebTeX-CN 维基

欢迎来到 **WebTeX-CN** 维基！

## 什么是 WebTeX-CN？

**WebTeX-CN** 是一个纯前端 JavaScript 工具，可将 [luatex-cn](https://github.com/open-guji/luatex-cn) 古籍垂直排版 TeX 文件转换为 HTML+CSS 网页。

它接收与 `luatex-cn` 兼容的 `.tex` 输入文件，解析其中的命令和内容，并在浏览器中渲染垂直的中国古籍排版。

### 与 luatex-cn 的关系

- **输入兼容**：支持相同的命令系统（`\夹注`、`\侧批`、`\抬头`等）
- **目标一致**：忠实再现中国古籍排版
- **输出不同**：`luatex-cn` 通过 LuaTeX 生成像素级的 PDF；`WebTeX-CN` 生成用于在线阅读的 HTML+CSS

### 设计原则

1. **结构忠实**：分页和字符定位必须与 luatex-cn 完全一致
2. **视觉近似**：CSS 渲染可能与 PDF 略有不同 — 这是可以接受的
3. **零后端**：所有处理均通过 JavaScript 在浏览器中完成
4. **模板驱动**：CSS 模板控制视觉样式（四库全书、红楼梦等）

## 导航

### 架构与设计
- [[Architecture]] — 流水线设计、模块结构、数据流
- [[TeX-Parser-Design]] — 分词器和解析器实现
- [[HTML-CSS-Layout]] — CSS 垂直排版策略
- [[Template-System]] — CSS 模板系统

### 参考
- [[Command-Reference]] — 完整的命令列表及其实现状态（已追踪 91 条命令）

### 规划
- [[Implementation-Roadmap]] — 功能路线图和优先级

## 快速开始

### 浏览器
```html
<script src="webtex-cn.js"></script>
<div id="container"></div>
<script>
  WebTeX.render('example.tex', '#container', { cssBasePath: './' });
</script>
```

### Node.js CLI
```bash
npx webtex-cn build example.tex -o output/
npx webtex-cn serve example.tex
```

### API
```js
import { renderToHTML, parse, layout } from 'webtex-cn';

// 完整流水线
const html = renderToHTML(texSource);

// 分步执行
const { ast } = parse(texSource);
const layoutResult = layout(ast);
// layoutResult.pages[0].items → 已定位的元素
```

## 项目统计

- **132 个测试项目** 涵盖 6 个测试模块
- **追踪 91 条命令**（37 条完全实现，15 条部分实现，27 条未实现，8 条不适用）
- **4 个 CSS 模板**：siku-quanshu (四库全书), siku-quanshu-colored (彩色四库), honglou (红楼), minimal (极简)
- **约 43KB** 压缩后的包大小
