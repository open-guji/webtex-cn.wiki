# WebTeX-CN Wiki

Welcome to the **WebTeX-CN** wiki!

## What is WebTeX-CN?

**WebTeX-CN** is a pure-frontend JavaScript tool that converts [luatex-cn](https://github.com/open-guji/luatex-cn) classical vertical-typesetting TeX files into HTML+CSS web pages.

It takes `.tex` input files compatible with `luatex-cn`, parses their commands and content, and renders vertical classical Chinese typesetting in the browser.

### Relationship to luatex-cn

- **Input compatible**: Supports the same command system (`\夹注`, `\侧批`, `\抬头`, etc.)
- **Same goal**: Faithful reproduction of classical Chinese book typesetting
- **Different output**: `luatex-cn` produces pixel-perfect PDF via LuaTeX; `WebTeX-CN` produces HTML+CSS for online reading

### Design Principles

1. **Structural fidelity**: Page breaks and character positioning must match luatex-cn exactly
2. **Visual approximation**: CSS rendering may differ slightly from PDF — that's acceptable
3. **Zero backend**: All processing happens in the browser via JavaScript
4. **Template-driven**: CSS templates control visual style (四库全书, 红楼梦, etc.)

## Navigation

### Architecture & Design
- [[Architecture]] — Pipeline design, module structure, data flow
- [[TeX-Parser-Design]] — Tokenizer and parser implementation
- [[HTML-CSS-Layout]] — CSS vertical typesetting strategy
- [[Template-System]] — CSS template system

### Reference
- [[Command-Reference]] — Complete command list with implementation status (91 commands tracked)

### Planning
- [[Implementation-Roadmap]] — Feature roadmap and priorities

## Quick Start

### Browser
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

// Full pipeline
const html = renderToHTML(texSource);

// Step by step
const { ast } = parse(texSource);
const layoutResult = layout(ast);
// layoutResult.pages[0].items → positioned elements
```

## Project Stats

- **132 tests** across 6 test modules
- **91 commands** tracked (37 full, 15 partial, 27 not implemented, 8 N/A)
- **4 CSS templates**: siku-quanshu, siku-quanshu-colored, honglou, minimal
- **~43KB** minified bundle size
