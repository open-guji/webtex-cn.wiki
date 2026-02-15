# CSS 模板系统设计

> 通过可替换的 CSS 模板实现不同古籍排版风格

## 1. 设计理念

WebTeX-CN 的模板系统对应 `luatex-cn` 的 `.cfg` 配置文件。

## 2. CSS 变量体系

模板参数通过 CSS 变量（Custom Properties）定义。模板文件只需覆盖这些变量即可改变视觉风格。

### 核心变量分类
- **页面尺寸**：`--wtc-page-width`, `--wtc-page-height`
- **网格参数**：`--wtc-grid-width`, `--wtc-grid-height`
- **字体样式**：`--wtc-font-family`, `--wtc-font-size`, `--wtc-font-color`
- **装饰与边框**：`--wtc-border-color`, `--wtc-emphasis-color`

## 3. 已有模板

- `siku-quanshu.css`: 四库全书黑白版。
- `siku-quanshu-colored.css`: 四库全书彩色版。
- `honglou.css`: 红楼梦甲戌本。

## 4. 加载机制

当解析器遇到 `\documentclass[模板名]{ltc-guji}` 时，会自动加载对应的 CSS 模板文件。
