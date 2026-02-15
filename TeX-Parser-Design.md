# TeX 解析器设计

> 将 luatex-cn 格式的 .tex 文件解析为结构化文档模型

## 1. 设计原则

- **有限解析**：不实现完整的 TeX 引擎，只解析 luatex-cn 使用的命令子集。
- **容错优先**：遇到不认识的命令时跳过而非报错。
- **流式处理**：Tokenizer 产出 Token 流，Parser 消费 Token 流生成 AST。

## 2. 词法分析器 (Tokenizer)

### Token 类型
- `COMMAND`: `\xxx` 命令
- `OPEN_BRACE`: `{`
- `CLOSE_BRACE`: `}`
- `TEXT`: 普通文本
- `NEWLINE`: 换行符 `\\`

### 中文支持
Tokenizer 支持识别 CJK 统一表意文字作为命令名称，这使得解析 `\夹注`, `\段落` 等中文命令成为可能。

## 3. 语法分析器 (Parser)

### AST 节点类型
解析后的文档被构建成一棵抽象语法树（AST），包含 `document`, `contentBlock`, `paragraph`, `jiazhu`, `sidenote` 等节点。

### 命令注册表
每个受支持的命令都在注册表中定义其参数模式（如 `required`, `optional`）：

```javascript
const commandRegistry = {
  '夹注': { args: ['optional', 'required'], node: 'jiazhu' },
  '侧批': { args: ['optional', 'required'], node: 'sidenote' },
  // ...
};
```

## 4. 特殊处理

- **模板映射**：解析 `\documentclass` 选项以映射对应的 CSS 模板。
- **配置收集**：收集 `\contentSetup`, `\pageSetup` 等命令的参数，用于动态修改 CSS 变量。
