# WebTeX-CN Architecture

> Convert luatex-cn `.tex` files to HTML+CSS for vertical Chinese typesetting

## 1. Project Goal

WebTeX-CN is a pure-frontend JavaScript tool that takes [luatex-cn](https://github.com/open-guji/luatex-cn) compatible `.tex` files and renders them as vertical Chinese text in the browser using HTML+CSS.

**Non-goals**: pixel-perfect reproduction. We aim for *structural fidelity* — same page breaks, same character counts per column, same layout logic — with visual rendering delegated to CSS.

## 2. Reference: luatex-cn Pipeline

luatex-cn uses a three-stage pipeline:

```
TeX source → LuaTeX engine
  Stage 1: Flatten  (linearize nested TeX nodes into flat tables)
  Stage 2: Layout   (grid computation → layout_map with page/col/row coordinates)
  Stage 3: Render   (assemble PDF nodes from layout_map)
→ PDF output
```

Key luatex-cn concepts we borrow:
- **Grid-based layout**: each character occupies a cell at (page, col, row)
- **Style registry**: styles get unique IDs, persist across page boundaries
- **Plugin architecture**: each feature (judou, jiazhu, meipi...) has `initialize/layout/render` methods
- **Separation of layout and rendering**: layout computes positions, render only visualizes

## 3. WebTeX-CN Pipeline (Redesigned)

```
TeX source
    ↓
┌─────────────────────────────────────────┐
│  Stage 1: PARSE                         │
│  Tokenizer → Parser + CommandRegistry   │
│  Output: AST (Abstract Syntax Tree)     │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  Stage 2: RESOLVE                       │
│  ConfigResolver                         │
│  Collects: template, grid config,       │
│    punctuation mode, style overrides,   │
│    metadata (title, chapter)            │
│  Output: ResolvedConfig                 │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  Stage 3: LAYOUT                        │
│  GridLayoutEngine (uses ResolvedConfig) │
│  Walks AST, assigns (page, col, row)   │
│  Handles: page breaks, jiazhu segments, │
│    judou punctuation, indentation       │
│  Output: LayoutResult                   │
│  *** THIS MUST MATCH luatex-cn ***      │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  Stage 4: RENDER                        │
│  HTMLRenderer (pure visualization)      │
│  Converts LayoutResult → HTML+CSS       │
│  No layout logic, no position computing │
│  Output: HTML string                    │
└─────────────────────────────────────────┘
```

### Critical Invariant

> **Layout stage must produce identical page breaks and character positions as luatex-cn.**
> Rendering stage may have visual differences (fonts, spacing, colors) — that's acceptable.
> But layout (which characters on which page, which column, which row) must match exactly.

## 4. Module Structure

```
src/
├── index.js                    # Public API
├── parser/
│   ├── tokenizer.js            # Lexical analysis: TeX → Token[]
│   ├── parser.js               # Syntactic analysis: Token[] → AST
│   ├── commands.js             # CommandRegistry: command definitions + schemas
│   └── index.js                # Module entry, dependency injection
├── model/
│   ├── nodes.js                # NodeType enum, createNode(), parseKeyValue()
│   └── config.js               # ResolvedConfig type, ConfigResolver
├── layout/
│   └── grid-layout.js          # GridLayoutEngine + layout() entry point
├── renderer/
│   └── html-renderer.js        # LayoutResult → HTML
├── utils/
│   ├── text.js                 # getPlainText, escapeHTML, parseColor
│   ├── jiazhu.js               # splitJiazhu, splitJiazhuMulti
│   └── judou.js                # getJudouRichText, judou classification
├── config/
│   └── templates.js            # Template CSS map, grid configs
└── templates/
    ├── base.css                # Shared CSS variables and base styles
    ├── siku-quanshu.css
    ├── siku-quanshu-colored.css
    ├── honglou.css
    └── minimal.css
```

## 5. Key Design Decisions

### 5.1 CommandRegistry: Rich Definitions

Current problem: commands.js only stores parsing hints (`{args, node, alias}`).

New design: each command definition includes:

```js
{
  // Parsing
  args: ['optional', 'required'],
  aliases: ['English', '简体', '繁体'],

  // Semantics
  category: 'annotation',     // annotation | decoration | layout | setup | structure | ignored
  nodeType: 'jiazhu',

  // Parameters
  params: {
    'font-size': { type: 'dimension', default: '0.7em' },
    'align': { type: 'enum', values: ['outward', 'inward'], default: 'outward' },
    'font-color': { type: 'color' },
  },

  // Behavior hints (for documentation and future plugin system)
  layout: 'inline',           // inline | block | float | marker
  description: 'Interlinear dual-column annotation',
}
```

This serves three purposes:
1. **Parsing**: how to consume tokens
2. **Documentation**: auto-generate Command Reference
3. **Future plugins**: each category can have its own layout/render handler

### 5.2 ConfigResolver: Centralized Configuration

Current problem: setup commands are collected by parser, then consumed separately by layout (for grid/punct mode) and renderer (for CSS variables). Template resolution is duplicated.

New design: a `ConfigResolver` that runs after parsing:

```js
// model/config.js
export function resolveConfig(ast) {
  return {
    templateId: 'siku-quanshu',
    grid: { nRows: 21, nCols: 8 },
    punctMode: 'normal',          // 'normal' | 'judou' | 'none'
    meta: { title: '...', chapter: '...' },
    cssOverrides: {               // CSS variable overrides from setup commands
      '--wtc-font-size': '22px',
      '--wtc-jiazhu-color': '#c00',
    },
    // Raw setup commands preserved for extensibility
    setupCommands: [...],
  };
}
```

Both layout and renderer receive this same object — single source of truth.

### 5.3 Strict Layout/Render Separation

**Layout** answers: "which page, which column, which row?"
- Input: AST + ResolvedConfig
- Output: LayoutResult `{ pages: [{items, floats, halfBoundary}], config }`
- Must match luatex-cn exactly
- No HTML generation, no CSS knowledge

**Renderer** answers: "what HTML/CSS for this positioned item?"
- Input: LayoutResult
- Output: HTML string
- May have visual differences (acceptable)
- No position computation, no grid math
- Does NOT import from layout module

### 5.4 Shared Utilities

Functions used by both layout and renderer move to `src/utils/`:
- `getPlainText(children)` → `utils/text.js`
- `splitJiazhu()`, `splitJiazhuMulti()` → `utils/jiazhu.js`
- `getJudouRichText()`, judou classification → `utils/judou.js`
- `escapeHTML()`, `parseColor()` → `utils/text.js`

This eliminates the current anti-pattern where renderer imports from layout.

### 5.5 Single Render Path

HTMLRenderer has a single entry point: `renderFromLayout(layoutResult)`.

The legacy `render()` / `renderPage()` methods that walked the AST directly (bypassing layout) have been removed. All call sites (CLI, public API, tests) now use the four-stage pipeline: parse → resolve → layout → renderFromLayout.

## 6. Data Flow Detail

### 6.1 AST Node Structure

```js
{
  type: NodeType.JIAZHU,       // from NodeType enum
  children: [...],              // child nodes (recursive)
  options: { align: 'outward' }, // parsed from [key=value]
  value: '...',                 // for simple nodes (TEXT, SPACE, etc.)
}
```

### 6.2 LayoutResult Structure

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
      halfBoundary: number,       // index where right half-page ends
    },
    ...
  ],
  config: ResolvedConfig,        // single source of truth
}
```

### 6.3 Marker Stack Pattern

Compound nodes (paragraph, list) can span page boundaries. The layout engine emits open/close markers:

```
Page 1:  PARAGRAPH_START → text items → (page break)
Page 2:  (continued) → text items → PARAGRAPH_END
```

The renderer maintains a marker stack. When splitting at page boundary:
1. Close all open markers (emit `</span>`)
2. Carry the open stack to the next half-page
3. Re-open all carried markers (emit `<span ...>`)

This ensures valid HTML across page breaks.

## 7. Template System

Templates are pure CSS files that override CSS custom properties:

```css
/* siku-quanshu.css */
[data-template="siku-quanshu"] {
  --wtc-page-background: #f5f0e8;
  --wtc-border-color: #8b4513;
  --wtc-font-family: "Noto Serif SC", serif;
}
```

Template resolution priority:
1. `\documentclass[template]{ltc-guji}` — template option
2. `\gujiSetup{template=...}` — runtime override
3. Default: `siku-quanshu`

Grid config is template-specific:
| Template | nRows | nCols |
|----------|-------|-------|
| siku-quanshu | 21 | 8 |
| siku-quanshu-colored | 21 | 8 |
| honglou | 20 | 9 |
| minimal | 21 | 8 |

## 8. CSS Layout Strategy

Vertical Chinese text uses `writing-mode: vertical-rl` (right-to-left columns, top-to-bottom characters).

Key CSS concepts:
- **inline direction** = vertical (top → bottom) = "height" in normal CSS
- **block direction** = horizontal (right → left) = "width" in normal CSS
- A `<br>` creates a column break (new column to the left)
- `inline-block` elements create sub-grids within the flow

Page structure:
```html
<div class="wtc-page">
  <!-- Right half-page -->
  <div class="wtc-spread wtc-spread-right">
    <div class="wtc-half-page wtc-half-right">
      <div class="wtc-content-border">
        <div class="wtc-content">
          <!-- vertical-rl text content -->
        </div>
      </div>
    </div>
    <div class="wtc-banxin"><!-- 版心: title, chapter, fish-tails --></div>
  </div>
  <!-- Left half-page -->
  <div class="wtc-spread wtc-spread-left">
    ...
  </div>
</div>
```

## 9. Comparison with luatex-cn Architecture

| Aspect | luatex-cn | WebTeX-CN |
|--------|-----------|-----------|
| Stage 1 | Flatten (TeX nodes → flat Lua tables) | Parse (TeX source → AST) |
| Stage 2 | Layout (grid computation → layout_map) | Layout (grid walk → LayoutResult) |
| Stage 3 | Render (layout_map → PDF nodes) | Render (LayoutResult → HTML) |
| Config | Implicit in TeX state | Explicit ResolvedConfig object |
| Style Registry | Attribute-based, cross-page | Marker stack pattern |
| Plugins | initialize/layout/render lifecycle | Command categories (future: plugin interface) |
| Grid | Physical coordinates in pt | Virtual grid (col, row), CSS does positioning |

## 10. Implementation Status

All P0–P3 features are implemented:

- **P0 Layout Accuracy**: Page breaks, character positioning, jiazhu segmentation, indentation — all match luatex-cn
- **P1 Core Commands**: Text flow, paragraphs, column breaks, jiazhu, decorations, setup commands
- **P2 Extended Commands**: Meipi, pizhu, sidenote, textbox, judou punctuation, lists
- **P3 Advanced Features**: Multi-page output, banxin (版心), template system, CLI tool

**132 tests** across 6 test modules. **91 commands** tracked (37 full, 15 partial, 27 not implemented, 8 N/A).
