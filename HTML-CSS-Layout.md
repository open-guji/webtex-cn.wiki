# HTML/CSS 竖排布局设计

> 用现代 CSS 实现古籍竖排的各种排版元素

## 1. CSS 竖排基础

WebTeX-CN 核心依赖现代浏览器的 `writing-mode: vertical-rl` 属性实现竖排：

```css
.wtc-content {
  writing-mode: vertical-rl;
  text-orientation: upright;
}
```

## 2. 核心元素实现

### 夹注 (Jiazhu)
采用双行小字实现，将注释文字分成左右两列（竖排时为上下两行）。通过 JavaScript 自动平衡两列字数。

### 侧批 (SideNote)
显示在两列正文之间的间隙中。通过绝对定位或 `ruby` 元素模拟实现。

### 眉批 (MeiPi)
显示在页面顶部（天头区域），支持自动避让多个批注。

### 版心 (BanXin)
古籍页面中间的装饰栏，包含鱼尾、书名、章节名和页码。

## 3. 装饰与边框

- **圈点**：使用 `text-emphasis`。
- **专名号**：使用 `text-decoration: underline`。
- **书名号**：使用 `text-decoration: underline wavy`。
- **边框**：使用组件化的 CSS border 和 column-rule。

## 4. 响应式适配
通过媒体查询适配移动端，在窄屏下自动切换为单屏或滚动模式。
