# WebTeX-CN 架构设计

> 将 luatex-cn `.tex` 文件转换为用于古籍垂直排版的 HTML+CSS

## 1. 项目目标

WebTeX-CN 是一个纯前端 JavaScript 工具，它接收与 [luatex-cn](https://github.com/open-guji/luatex-cn) 兼容的 `.tex` 文件，并使用 HTML+CSS 在浏览器中将其渲染为垂直排版的中文文本。

**非目标**：像素级的完美还原。我们的目标是**结构忠实**（相同的分页、每列相同的字符数、相同的布局逻辑），而视觉渲染则交给 CSS 处理。

## 2. 参考：luatex-cn 流水线

luatex-cn 使用三阶段流水线：

```
TeX 源码 → LuaTeX 引擎
  阶段 1: 扁平化 Flatten (将嵌套的 TeX 节点线性化为平面的表)
  阶段 2: 布局 Layout (网格计算 → 带有页面/列/行坐标的 layout_map)
  阶段 3: 渲染 Render (根据 layout_map 组装 PDF 节点)
→ PDF 输出
```

我们借用的 luatex-cn 核心概念：
- **基于网格的布局**：每个字符占据 (page, col, row) 坐标下的一个单元格
- **样式注册表**：样式具有唯一的 ID，并可跨页面边界持久存在
- **插件架构**：每个功能（句读、夹注、眉批……）都有 `initialize/layout/render` 方法
- **布局与渲染分离**：布局计算位置，渲染仅执行可视化

## 3. WebTeX-CN 流水线（重新设计）

```
TeX 源码
    ↓
┌─────────────────────────────────────────┐
│  阶段 1: 解析 PARSE                      │
│  分词器 Tokenizer → 解析器 Parser + 命令注册表 │
│  输出：抽象语法树 AST (Abstract Syntax Tree)  │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  阶段 2: 解析配置 RESOLVE                 │
│  配置解析器 ConfigResolver               │
│  收集：模板、网格配置、                    │
│    标点模式、样式覆盖、                    │
│    元数据（标题、章节）                    │
│  输出：已解析配置 ResolvedConfig          │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  阶段 3: 布局 LAYOUT                     │
│  网格布局引擎 GridLayoutEngine (使用配置)  │
│  遍历 AST，分配 (page, col, row) 坐标    │
│  处理：分页、夹注分段、                    │
│    句读标点、缩进                          │
│  输出：布局结果 LayoutResult              │
│  *** 此阶段必须与 luatex-cn 匹配 ***      │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  阶段 4: 渲染 RENDER                     │
│  HTML 渲染器 HTMLRenderer (纯可视化)      │
│  将 LayoutResult 转换为 HTML+CSS        │
│  不包含布局逻辑，不计算位置                │
│  输出：HTML 字符串                       │
└─────────────────────────────────────────┘
```

### 关键不变性

> **布局阶段产生的分页和字符位置必须与 luatex-cn 产生的一致。**
> 渲染阶段可以有视觉差异（字体、间距、颜色）——这是可以接受的。
> 但布局（哪个字符在哪个页面、哪一列、哪一行）必须完全匹配。

## 4. 模块结构

```
src/
├── index.js                    # 公共 API
├── parser/
│   ├── tokenizer.js            # 词法分析：TeX → Token[]
│   ├── parser.js               # 语法分析：Token[] → AST
│   ├── commands.js             # 命令注册表：命令定义 + Schema
│   └── index.js                # 模块入口，依赖注入
├── model/
│   ├── nodes.js                # 节点类型枚举 NodeType, createNode(), parseKeyValue()
│   └── config.js               # 已解析配置类型 ResolvedConfig, ConfigResolver
├── layout/
│   └── grid-layout.js          # 网格布局引擎 GridLayoutEngine + layout() 入口
├── renderer/
│   └── html-renderer.js        # LayoutResult → HTML
├── utils/
│   ├── text.js                 # getPlainText, escapeHTML, parseColor
│   ├── jiazhu.js               # splitJiazhu, splitJiazhuMulti
│   └── judou.js                # getJudouRichText, 句读分类
├── config/
│   └── templates.js            # 模板 CSS 映射，网格配置
└── templates/
    ├── base.css                # 共享 CSS 变量和基础样式
    ├── siku-quanshu.css
    ├── siku-quanshu-colored.css
    ├── honglou.css
    └── minimal.css
```

## 5. 关键设计决策

### 5.1 命令注册表：丰富定义

当前的命令定义仅存储解析提示（`{args, node, alias}`）。

新设计：每个命令定义包括：

```js
{
  // 解析
  args: ['optional', 'required'],
  aliases: ['English', '简体', '繁体'],

  // 语义
  category: 'annotation',     // annotation | decoration | layout | setup | structure | ignored
  nodeType: 'jiazhu',

  // 参数
  params: {
    'font-size': { type: 'dimension', default: '0.7em' },
    'align': { type: 'enum', values: ['outward', 'inward'], default: 'outward' },
    'font-color': { type: 'color' },
  },

  // 行为提示（用于文档和未来的插件系统）
  layout: 'inline',           // inline | block | float | marker
  description: '行间双列夹注',
}
```

这有三个目的：
1. **解析**：如何消费 Token
2. **文档**：自动生成《命令参考》
3. **未来插件**：每个类别可以拥有自己的布局/渲染处理器

### 5.2 配置解析：集中化配置

当前问题：设置命令由解析器收集，然后分别由布局阶段（用于网格/标点模式）和渲染阶段（用于 CSS 变量）消费。模板解析逻辑存在重复。

新设计：解析后运行 `ConfigResolver`：

```js
// model/config.js
export function resolveConfig(ast) {
  return {
    templateId: 'siku-quanshu',
    grid: { nRows: 21, nCols: 8 },
    punctMode: 'normal',          // 'normal' | 'judou' | 'none'
    meta: { title: '...', chapter: '...' },
    cssOverrides: {               // 来自设置命令的 CSS 变量覆盖
      '--wtc-font-size': '22px',
      '--wtc-jiazhu-color': '#c00',
    },
    // 为扩展性保留原始设置命令
    setupCommands: [...],
  };
}
```

布局和渲染阶段都接收相同的对象——单一事实来源。

### 5.3 严格的布局/渲染分离

**布局阶段**回答：“哪个页面、哪一列、哪一行？”
- 输入：AST + ResolvedConfig
- 输出：布局结果 LayoutResult `{ pages: [{items, floats, halfBoundary}], config }`
- 必须与 luatex-cn 完全匹配
- 不产生 HTML，不具备 CSS 知识

**渲染阶段**回答：“给这个定位好的项什么 HTML/CSS？”
- 输入：LayoutResult
- 输出：HTML 字符串
- 允许有视觉差异（可接受）
- 不计算位置，不进行网格数学运算
- **不**从布局模块导入任何内容

### 5.4 共享工具函数

布局和渲染阶段共同使用的函数移动到 `src/utils/`：
- `getPlainText(children)` → `utils/text.js`
- `splitJiazhu()`, `splitJiazhuMulti()` → `utils/jiazhu.js`
- `getJudouRichText()`, 句读分类 → `utils/judou.js`
- `escapeHTML()`, `parseColor()` → `utils/text.js`

这消除了渲染器从布局模块导入内容的架构反模式。

### 5.5 单一渲染路径

HTMLRenderer 具有单一入口点：`renderFromLayout(layoutResult)`。

移除了直接遍历 AST（绕过布局）的旧 `render()` / `renderPage()` 方法。所有调用方（CLI、公共 API、测试）现在统一使用四阶段流水线：parse → resolve → layout → renderFromLayout。

## 6. 数据流详情

### 6.1 AST 节点结构

```js
{
  type: NodeType.JIAZHU,       // 来自 NodeType 枚举
  children: [...],              // 子节点（递归）
  options: { align: 'outward' }, // 从 [key=value] 解析
  value: '...',                 // 用于简单节点 (TEXT, SPACE, etc.)
}
```

### 6.2 LayoutResult 结构

```js
{
  pages: [
    {
      items: [
        { node, col, row, indent, jiazhuSegments?, ... },
        { node: { type: LayoutMarker.PARAGRAPH_START }, col, row, indent, paragraphNode },
        ...
      ],
      floats: [node, ...],       // MEIPI, PIZHU, STAMP
      halfBoundary: number,       // 右半页结束的索引
    },
    ...
  ],
  config: ResolvedConfig,        // 单一事实来源
}
```

### 6.3 标记栈模式 (Marker Stack Pattern)

复合节点（段落、列表）可以跨页面。布局引擎发出开启/关闭标记：

```
第 1 页: PARAGRAPH_START → 文本项 → (分页)
第 2 页: (续) → 文本项 → PARAGRAPH_END
```

渲染器维护一个标记栈。在页面边界拆分时：
1. 关闭所有已启用的标记（发出 `</span>`）
2. 将开启中的标记栈携带到下一个半页
3. 重新开启所有携带的标记（发出 `<span ...>`）

这确保了跨页渲染出的 HTML 是合法的。

## 7. 模板系统

模板是纯 CSS 文件，用于覆盖 CSS 自定义属性：

```css
/* siku-quanshu.css */
[data-template="siku-quanshu"] {
  --wtc-page-background: #f5f0e8;
  --wtc-border-color: #8b4513;
  --wtc-font-family: "Noto Serif SC", serif;
}
```

模板解析优先级：
1. `\documentclass[template]{ltc-guji}` — 模板选项
2. `\gujiSetup{template=...}` — 运行时覆盖
3. 默认值：`siku-quanshu` (四库全书)

网格配置是特定于模板的：
| 模板 | 行数 (nRows) | 列数 (nCols) |
|----------|-------|-------|
| siku-quanshu | 21 | 8 |
| siku-quanshu-colored | 21 | 8 |
| honglou | 20 | 9 |
| minimal | 21 | 8 |

## 8. CSS 布局策略

垂直中文文本使用 `writing-mode: vertical-rl`（从右向左的列，从上到下的字符）。

核心 CSS 概念：
- **行内方向 (inline direction)** = 垂直 (上 → 下) = 普通 CSS 中的 "height"
- **块方向 (block direction)** = 水平 (右 → 左) = 普通 CSS 中的 "width"
- 一个 `<br>` 创建一个列分隔（左侧开启新列）
- `inline-block` 元素在流中创建子网格

页面结构：
```html
<div class="wtc-page">
  <!-- 右半页 -->
  <div class="wtc-spread wtc-spread-right">
    <div class="wtc-half-page wtc-half-right">
      <div class="wtc-content-border">
        <div class="wtc-content">
          <!-- vertical-rl 文本内容 -->
        </div>
      </div>
    </div>
    <div class="wtc-banxin"><!-- 版心：标题、章节、鱼尾 --></div>
  </div>
  <!-- 左半页 -->
  <div class="wtc-spread wtc-spread-left">
    ...
  </div>
</div>
```

## 9. 与 luatex-cn 架构对比

| 维度 | luatex-cn | WebTeX-CN |
|--------|-----------|-----------|
| 阶段 1 | Flatten (TeX 节点 → 平面 Lua 表) | Parse (TeX 源码 → AST) |
| 阶段 2 | Layout (网格计算 → layout_map) | Layout (遍历网格 → LayoutResult) |
| 阶段 3 | Render (layout_map → PDF 节点) | Render (LayoutResult → HTML) |
| 配置 | 隐式存在于 TeX 状态中 | 显式的 ResolvedConfig 对象 |
| 样式注册 | 基于属性，跨页面 | 标记栈模式 |
| 插件 | initialize/layout/render 生命周期 | 命令类别（未来：插件接口） |
| 网格 | 物理坐标 (pt) | 虚拟网格 (col, row), CSS 负责定位 |

## 10. 实现状态

所有 P0–P3 功能均已实现：

- **P0 布局准确性**：分页、字符定位、夹注分段、缩进——全部与 luatex-cn 匹配
- **P1 核心命令**：文本流、段落、换列、夹注、装饰项、设置命令
- **P2 扩展命令**：眉批、批注、侧注、文本框、句读标点、列表
- **P3 高级功能**：多页输出、版心、模板系统、CLI 工具

**132 个测试项目**涵盖 6 个测试模块。**追踪 91 条命令**（37 条完全实现，15 条部分实现，27 条未实现，8 条不适用）。
