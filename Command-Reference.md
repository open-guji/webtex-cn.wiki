# 命令参考

> luatex-cn 命令完整列表及其在 WebTeX-CN 中的实现状态。
>
> 参考资料：[luatex-cn 命令参考](https://github.com/open-guji/luatex-cn/wiki/Command-Reference)

## 状态说明

| 符号 | 含义 |
|--------|---------|
| :white_check_mark: | 完全实现 |
| :large_orange_diamond: | 部分实现（基础支持，缺失部分参数） |
| :x: | 未实现 |
| :no_entry: | 不适用（仅限 PDF、特定字体或调试命令） |

---

## 1. 页面设置 (Page Setup)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\pageSetup` | `\页面设置` | 页面几何尺寸与页边距 | :large_orange_diamond: | 仅支持通过 CSS 变量覆盖；暂不支持 `page-split`, `page-number-style` |
| `\enableSplitPage` | `\启用分页裁剪` | 小册子模式裁剪 | :no_entry: | PDF 打印功能 |
| `\disableSplitPage` | `\禁用分页裁剪` | 禁用小册子裁剪 | :no_entry: | 已解析但被忽略 |
| `\SetPageNumber` | `\设置页码` | 设置页码计数器 | :x: | |
| `\ResetPageNumber` | `\重置页码` | 将页码计数器重置为 1 | :x: | |

## 2. 内容区域 (Content Area)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\contentSetup` | `\内容设置` | 排版与网格配置 | :large_orange_diamond: | `font-size`, `font-color`, `border-color`, `border-thickness` 已映射到 CSS 变量；暂不支持 `n-column`, `n-char-per-col`, `layout-mode`, `paragraph-spacing` |
| `\Content` | `\内容` | 将文本直接发送到网格引擎 | :x: | 请改用 `\begin{正文}` |
| `\Space` | `\空格` | 插入 N 个全角空格 | :white_check_mark: | |
| `\begin{BodyText}` | `\begin{正文}` | 正文块环境 | :white_check_mark: | |

## 3. 样式 (Styling)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\Style` | `\样式` | 行内样式覆盖 | :x: | 未解析 |
| `\begin{StyleEnv}` | `\begin{样式环境}` | 样式环境 | :x: | 未解析 |

## 4. 栏目与文本流 (Columns & Text Flow)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\Column` | `\行` | 单行/列文本 | :x: | |
| `\LastColumn` | — | 最终列内容 | :x: | |
| `\TextFlow` | `\文本流` | 双行联排注释 | :x: | |
| `\DanHangJiaZhu` | `\单行夹注` | 单行夹注 | :large_orange_diamond: | 解析带 `single: true` 标记，渲染效果同普通夹注 |
| `\begin{TextFlowEnv}` | `\begin{文本流环境}` | 文本流环境 | :x: | |

## 5. 文本框 (Text Boxes)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\TextBox` | `\文本框` | 多列文本框 | :large_orange_diamond: | 支持基础高度/边框/颜色；暂不支持 `n-cols`, `distribute`, `floating`, `border-shape` |
| `\FillTextBox` | `\填充文本框` | 填充文本框 | :large_orange_diamond: | 支持基础高度 |
| `\反白` | `\inverted` | 黑底白字 | :white_check_mark: | |
| `\八角框` | `\octagon` | 八角形边框 | :white_check_mark: | 使用 CSS clip-path 实现 |
| `\带圈` | `\circled` | 圆形边框 | :white_check_mark: | |
| `\反白八角框` | `\invertedOctagon` | 反白 + 八角形 | :white_check_mark: | |

## 6. 段落与缩进 (Paragraphs & Indentation)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\begin{Paragraph}` | `\begin{段落}` | 带缩进的段落 | :white_check_mark: | 支持 `indent` 参数；暂不支持 `first-indent`, `bottom-indent` |
| `\SetIndent` | `\设置缩进` | 强制缩进值 | :white_check_mark: | |
| `\抬头` | `\TaiTou` | 换行并抬升高度 | :white_check_mark: | |
| `\平抬` | — | 0 级抬头 | :white_check_mark: | |
| `\单抬` | `\單抬` | 1 级抬头 | :white_check_mark: | |
| `\双抬` | `\雙抬` | 2 级抬头 | :white_check_mark: | |
| `\三抬` | — | 3 级抬头 | :white_check_mark: | |
| `\挪抬` | `\NuoTai` | 行内插入 N 个空格 | :white_check_mark: | |
| `\空抬` | `\KongTai` | 行内插入 1 个空格 | :white_check_mark: | |
| `\相对抬头` | `\XiangDuiTaiTou` | 相对抬升 | :large_orange_diamond: | 已解析，处理方式同普通抬头 |
| `\换行` | `\HuanHang` | 强制换列 | :white_check_mark: | |

## 7. 夹注与批注 (Annotations)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\JiaZhu` | `\夹注` | 行内双列小字 | :white_check_mark: | 支持多段跨页、句读模式及对齐参数 |
| `\按` | `\謹按`, `\案`等 | 夹注变体 | :white_check_mark: | 所有别名均已解析 |
| `\注` | `\註` | 夹注变体 | :white_check_mark: | |
| `\標` | `\提` | 夹注变体 | :white_check_mark: | |
| `\begin{JiaZhuEnv}` | `\begin{夹注环境}` | 夹注环境 | :white_check_mark: | |
| `\jiazhuSetup` | `\夹注设置` | 夹注默认配置 | :large_orange_diamond: | 已映射 `font-size`, `color`；暂不支持 `font`, `align` |
| `\SideNode` | `\侧批`, `\CePi` | 边栏注 | :white_check_mark: | 支持 `yoffset`, `color`, `font-size` |
| `\sidenodeSetup` | `\侧批设置` | 侧批默认配置 | :large_orange_diamond: | 已映射 `font-size`, `color` |

## 8. 浮动批注 (Floating Annotations)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\MeiPi` | `\眉批` | 天头批注 | :large_orange_diamond: | 自动定位；暂不支持 `spacing`, `gap`, `grid-width/height` |
| `\meipiSetup` | `\眉批设置` | 眉批默认配置 | :large_orange_diamond: | 已映射 `font-size`, `color` |
| `\PiZhu` | `\批注` | 浮动批注 | :large_orange_diamond: | 支持 `x`, `y`, `color`, `font-size`；暂不支持 `height`, `grid-width/height` |
| `\pizhuSetup` | `\批注设置` | 批注默认配置 | :large_orange_diamond: | 已映射 `font-size`, `color` |

## 9. 脚注 (Footnotes)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\Footnote` | `\脚注` | 插入脚注 | :x: | |
| `\FlushFootnote` | `\输出脚注` | 输出缓存的脚注 | :x: | |
| `\footnoteSetup` | `\脚注设置` | 脚注配置 | :x: | |
| `\ResetFootnoteCounter` | `\重置脚注计数` | 重置脚注计数器 | :x: | |

## 10. 元数据 (Metadata)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\metadataSetup` | `\元数据设置` | 文档元数据 | :x: | |
| `\title` | — | 书名 | :white_check_mark: | 显示在版心中 |
| `\publisher` | `\出版商` | 出版商名称 | :x: | |
| `\ChapterMarker` | `\章节标记` | 章节标记 | :x: | |
| `\chapter` | — | 章节标题 | :white_check_mark: | 显示在版心中，重置页码计数（计数功能未实现） |

## 11. 标点 (Punctuation)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\punctSetup` | `\标点设置` | 标点配置 | :x: | `punct-style`, `punct-squeeze`, `punct-hanging`, `kinsoku` |
| `\大陆标点风格` | `\DaLuBiaoDianFengGe` | 大陆标点风格 | :x: | |
| `\台湾标点风格` | `\TaiWanBiaoDianFengGe` | 台湾标点风格 | :x: | |

## 12. 古籍模板 (Guji Templates)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\gujiSetup` | `\古籍设置` | 加载预设模板 | :white_check_mark: | 支持 `template` 参数 |
| `\defineGujiTemplate` | `\定义古籍模板` | 定义自定义模板 | :x: | |

## 13. 句读 (Judou)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\judouSetup` | `\句读设置` | 句读配置 | :x: | `judou-pos`, `judou-size`, `judou-color`, `punct-mode` |
| `\JudouOn` | `\开启句读`, `\句读模式` | 启用句读模式 | :white_check_mark: | |
| `\JudouOff` | `\关闭句读`, `\正常标点模式` | 禁用句读模式 | :white_check_mark: | |
| `\NonePunctuationMode` | `\无标点模式` | 移除所有标点 | :white_check_mark: | |
| `\NormalPunctuationMode` | `\正常标点模式` | 标准标点 | :white_check_mark: | 同 JudouOff |
| `\JudouPunctuationMode` | `\句读模式` | 古籍句读模式 | :white_check_mark: | 同 JudouOn |

## 14. 版心 (Banxin)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\banxinSetup` | `\版心设置` | 版心配置 | :large_orange_diamond: | 已映射 `width`, `font-size`；暂不支持 `banxin-upper-ratio`, `banxin-divider`, `chapter`, `page-number` 子参数 |

## 15. 装饰 (Decorations)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\EmphasisMark` | `\圈点`, `\着重号` | 圈点标记 | :white_check_mark: | 使用 CSS `text-emphasis` 实现 |
| `\decorate` | `\装饰` | 通用装饰 | :large_orange_diamond: | 已解析；暂未渲染 `char`, `color`, `xoffset` 参数 |
| `\ProperNameMark` | `\专名号`, `\Underline`, `\下划线` | 专名号/下划线 | :white_check_mark: | 使用 CSS `text-decoration: underline` 实现 |
| `\BookTitleMark` | `\书名号`, `\WavyUnderline`, `\波浪线` | 书名号/波浪线 | :white_check_mark: | 使用 CSS `text-decoration: underline wavy` 实现 |
| `\fix` | `\改` | 修改标记 | :white_check_mark: | 使用 CSS `text-decoration: line-through` 实现 |
| `\LineMark` | `\线标` | 通用线标 | :x: | `type`, `color`, `offset`, `amplitude` |

## 16. 古籍排版布局 (Classical Layouts)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\begin{TitlePage}` | `\begin{书名页}` | 古籍书名页 | :x: | |
| `\begin{SinglePage}` | `\begin{单页}` | 单页模式 | :x: | |
| `\begin{Cover}` | `\begin{封面}` | 封面页 | :x: | |
| `\条目` | `\TiaoMu`, `\條目` | 目录条目 | :white_check_mark: | 基于级别的缩进 |

## 17. 印章 (Seals)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\YinZhang` | `\印章` | 叠加印章图像 | :large_orange_diamond: | 支持基础定位；暂不支持 `page` 参数 |

## 18. 文档结构 (Document Structure)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\documentclass` | — | 文档类与模板 | :white_check_mark: | 已提取模板信息 |
| `\begin{document}` | — | 文档正文 | :white_check_mark: | |
| `\begin{列表}` | — | 列表环境 | :white_check_mark: | `\item` 分组 |

## 19. 字体（不适用） (Fonts)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\ApplyAutoFont` | `\应用自动字体` | 自动检测字体 | :no_entry: | 浏览器负责处理字体 |
| `\DeclareFontFallback` | `\声明字体递补` | 字体回退链 | :no_entry: | 使用 CSS font-family |
| `\setfontfamily` | `\设置字体族` | 设置字体族 | :no_entry: | 请使用 CSS |
| `\setmainfont` | `\设置字体` | 设置主字体 | :no_entry: | 已解析但被忽略 |

## 20. 调试（不适用） (Debug)

| 命令 | 别名 | 描述 | 状态 | 备注 |
|---------|---------|-------------|--------|-------|
| `\LtcDebugOn` | `\开启调试` | 启用调试 | :no_entry: | 已解析但被忽略 |
| `\LtcDebugOff` | `\关闭调试` | 禁用调试 | :no_entry: | 已解析但被忽略 |
| `\LtcShowFrame` | `\显示边框` | 显示文本边界 | :x: | 可通过 CSS 调试层实现 |
| `\LtcShowGrid` | `\显示网格` | 显示坐标网格 | :x: | 可通过 CSS 调试层实现 |

## 21. 忽略的命令 (Ignored Commands)

这些命令已被解析但被静默忽略（在 Web 环境中无对应功能）：

| 命令 | 原因 |
|---------|--------|
| `\usepackage` | 宏包加载是隐式的 |
| `\RequirePackage` | 同上 |
| `\pagestyle` | 无 PDF 页面样式 |
| `\noindent` | 处理方式不同 |
| `\par` | 通过空行实现分段 |
| `\relax` | TeX 内部命令 |
| `\ignorespaces` | TeX 内部命令 |
| `\definecolor` | 请使用 CSS 颜色 |
| `\AddToHook` | TeX 钩子系统 |

---

## 实现摘要 (Implementation Summary)

| 类别 | 总计 | :white_check_mark: | :large_orange_diamond: | :x: | :no_entry: |
|----------|-------|-----|------|-----|------|
| 页面设置 | 5 | 0 | 1 | 2 | 2 |
| 内容区域 | 4 | 2 | 1 | 1 | 0 |
| 样式 | 2 | 0 | 0 | 2 | 0 |
| 栏目与文本流 | 5 | 0 | 1 | 4 | 0 |
| 文本框 | 6 | 4 | 2 | 0 | 0 |
| 段落与缩进 | 11 | 9 | 1 | 1 | 0 |
| 夹注与批注 | 8 | 6 | 2 | 0 | 0 |
| 浮动批注 | 4 | 0 | 4 | 0 | 0 |
| 脚注 | 4 | 0 | 0 | 4 | 0 |
| 元数据 | 4 | 2 | 0 | 2 | 0 |
| 标点 | 3 | 0 | 0 | 3 | 0 |
| 古籍模板 | 2 | 1 | 0 | 1 | 0 |
| 句读 | 6 | 5 | 0 | 1 | 0 |
| 版心 | 1 | 0 | 1 | 0 | 0 |
| 装饰 | 6 | 4 | 1 | 1 | 0 |
| 古籍排版布局 | 4 | 1 | 0 | 3 | 0 |
| 印章 | 1 | 0 | 1 | 0 | 0 |
| 文档结构 | 3 | 3 | 0 | 0 | 0 |
| 字体 | 4 | 0 | 0 | 0 | 4 |
| 调试 | 4 | 0 | 0 | 2 | 2 |
| **总计** | **91** | **37** | **15** | **27** | **8** |
