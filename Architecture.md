# WebTeX-CN 整体架构设计

> 将 luatex-cn 古籍竖排 TeX 文件转换为 HTML+CSS 网页展示

## 1. 项目定位

WebTeX-CN 是一个纯前端 JavaScript 工具，接收与 [luatex-cn](https://github.com/open-guji/luatex-cn) 兼容的 `.tex` 输入文件，解析其中的命令和内容，在浏览器中生成竖排古籍排版的 HTML+CSS 页面。

### 核心目标
- **输入兼容**：接受 luatex-cn 的 `.tex` 文件格式，支持相同的命令体系
- **网页展示**：通过 HTML + CSS（`writing-mode: vertical-rl`）实现竖排
- **大致还原**：不追求精确到像素的还原，而是大致呈现竖排效果
- **模板化**：通过 CSS 模板切换字体、间距、配色等样式
- **纯前端**：全部由 JavaScript 在浏览器端完成，无需后端

## 2. 与 luatex-cn 的关系

```
luatex-cn 流水线（PDF 输出）：
  .tex → LuaTeX 引擎 → 三阶段流水线（展平→布局→渲染）→ PDF

WebTeX-CN 流水线（HTML 输出）：
  .tex → JavaScript TeX 解析器 → HTML DOM 生成器 → CSS 竖排渲染 → 网页
```

### 关键差异
| 方面 | luatex-cn | WebTeX-CN |
|------|-----------|-----------|
| 排版引擎 | LuaTeX（网格精确定位） | CSS `writing-mode: vertical-rl` |
| 布局精度 | 像素级精确 | 大致还原，依赖浏览器排版 |
| 输出格式 | PDF | HTML + CSS |
| 运行环境 | TeX Live 命令行 | 浏览器 / Node.js |
| 分页 | 物理分页 | CSS 分页（可选） |

## 3. 整体架构

```mermaid
graph TD
    A["用户 .tex 文件"] --> B["Layer 1: TeX 解析器 (tex-parser.js)"]
    B --> C["Layer 2: 文档模型 (document-model.js)"]
    C --> D["Layer 3: HTML 生成器 (html-generator.js)"]
    D --> E["Layer 4: CSS 模板系统 (templates/)"]
    
    subgraph "Parser"
    B1[Tokenizer]
    B2[Parser]
    end
    
    subgraph "Document Model"
    C1[DocumentNode]
    C2[Jiazhu/Sidenote/etc.]
    end
```

## 4. 核心模块划分

### 4.1 TeX 解析器 (`src/parser/`)
负责将 `.tex` 文件解析为结构化的文档 AST。包含词法分析（Tokenizer）、语法分析（Parser）、命令注册表和环境注册表。

### 4.2 文档模型 (`src/model/`)
定义文档的内部数据结构，如正文块、段落、夹注、侧批、眉批等节点。

### 4.3 HTML 生成器 (`src/renderer/`)
将文档模型渲染为 HTML，包含主渲染器、分页构建器和工具函数。

### 4.4 CSS 模板 (`src/templates/`)
可替换的 CSS 样式文件，包括 `base.css`（基础样式）以及具体风格的模板（如 `siku-quanshu.css`）。

## 5. 使用方式

### 方式 A：静态 HTML 文件（推荐）
```html
<script src="webtex-cn/webtex-cn.js"></script>
<div id="webtex-container"></div>
<script>
  WebTeX.render('example.tex', '#webtex-container');
</script>
```

### 方式 B：Node.js 预编译
```bash
npx webtex-cn build example.tex -o output/
```
