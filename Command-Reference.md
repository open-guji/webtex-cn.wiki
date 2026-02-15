# Command Reference

> Complete list of luatex-cn commands and their WebTeX-CN implementation status.
>
> Reference: [luatex-cn Command Reference](https://github.com/open-guji/luatex-cn/wiki/Command-Reference)

## Status Legend

| Symbol | Meaning |
|--------|---------|
| :white_check_mark: | Fully implemented |
| :large_orange_diamond: | Partially implemented (basic support, some params missing) |
| :x: | Not implemented |
| :no_entry: | Not applicable (PDF-only, font-specific, or debug) |

---

## 1. Page Setup

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\pageSetup` | `\页面设置` | Page geometry and margins | :large_orange_diamond: | CSS variable overrides only; `page-split`, `page-number-style` not supported |
| `\enableSplitPage` | `\启用分页裁剪` | Brochure-mode cutting | :no_entry: | PDF printing feature |
| `\disableSplitPage` | `\禁用分页裁剪` | Disable brochure cutting | :no_entry: | Parsed and ignored |
| `\SetPageNumber` | `\设置页码` | Set page counter | :x: | |
| `\ResetPageNumber` | `\重置页码` | Reset page counter to 1 | :x: | |

## 2. Content Area

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\contentSetup` | `\内容设置` | Typography and grid config | :large_orange_diamond: | `font-size`, `font-color`, `border-color`, `border-thickness` mapped to CSS vars; `n-column`, `n-char-per-col`, `layout-mode`, `paragraph-spacing` not supported |
| `\Content` | `\内容` | Direct text to grid engine | :x: | Use `\begin{正文}` instead |
| `\Space` | `\空格` | Insert N full-width spaces | :white_check_mark: | |
| `\begin{BodyText}` | `\begin{正文}` | Content block environment | :white_check_mark: | |

## 3. Styling

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\Style` | `\样式` | Inline style overrides | :x: | Not parsed |
| `\begin{StyleEnv}` | `\begin{样式环境}` | Style environment | :x: | Not parsed |

## 4. Columns & Text Flow

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\Column` | `\行` | Single-column text | :x: | |
| `\LastColumn` | — | Content in final column | :x: | |
| `\TextFlow` | `\文本流` | Double-row annotation | :x: | |
| `\DanHangJiaZhu` | `\单行夹注` | Single-column annotation | :large_orange_diamond: | Parsed with `single: true` flag, rendered same as regular jiazhu |
| `\begin{TextFlowEnv}` | `\begin{文本流环境}` | TextFlow environment | :x: | |

## 5. Text Boxes

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\TextBox` | `\文本框` | Multi-column text box | :large_orange_diamond: | Basic height/border/colors; `n-cols`, `distribute`, `floating`, `border-shape` not supported |
| `\FillTextBox` | `\填充文本框` | Fill text box | :large_orange_diamond: | Basic height support |
| `\反白` | `\inverted` | White-on-black text | :white_check_mark: | |
| `\八角框` | `\octagon` | Octagonal border | :white_check_mark: | CSS clip-path |
| `\带圈` | `\circled` | Circular border | :white_check_mark: | |
| `\反白八角框` | `\invertedOctagon` | Inverted + octagonal | :white_check_mark: | |

## 6. Paragraphs & Indentation

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\begin{Paragraph}` | `\begin{段落}` | Paragraph with indent | :white_check_mark: | `indent` param supported; `first-indent`, `bottom-indent` not |
| `\SetIndent` | `\设置缩进` | Force indent value | :white_check_mark: | |
| `\抬头` | `\TaiTou` | New column with elevation | :white_check_mark: | |
| `\平抬` | — | Taitou level 0 | :white_check_mark: | |
| `\单抬` | `\單抬` | Taitou level 1 | :white_check_mark: | |
| `\双抬` | `\雙抬` | Taitou level 2 | :white_check_mark: | |
| `\三抬` | — | Taitou level 3 | :white_check_mark: | |
| `\挪抬` | `\NuoTai` | Insert N spaces inline | :white_check_mark: | |
| `\空抬` | `\KongTai` | Insert 1 space inline | :white_check_mark: | |
| `\相对抬头` | `\XiangDuiTaiTou` | Relative elevation | :large_orange_diamond: | Parsed, treated same as taitou |
| `\换行` | `\HuanHang` | Force column break | :white_check_mark: | |

## 7. Annotations

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\JiaZhu` | `\夹注` | Interlinear dual-column | :white_check_mark: | Multi-segment page breaks, judou mode, align param |
| `\按` | `\謹按`, `\案`, etc. | Jiazhu variants | :white_check_mark: | All aliases resolved |
| `\注` | `\註` | Jiazhu variant | :white_check_mark: | |
| `\標` | `\提` | Jiazhu variant | :white_check_mark: | |
| `\begin{JiaZhuEnv}` | `\begin{夹注环境}` | Jiazhu environment | :white_check_mark: | |
| `\jiazhuSetup` | `\夹注设置` | Jiazhu defaults | :large_orange_diamond: | `font-size`, `color` mapped; `font`, `align` not |
| `\SideNode` | `\侧批`, `\CePi` | Margin annotation | :white_check_mark: | `yoffset`, `color`, `font-size` supported |
| `\sidenodeSetup` | `\侧批设置` | Sidenote defaults | :large_orange_diamond: | `font-size`, `color` mapped |

## 8. Floating Annotations

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\MeiPi` | `\眉批` | Header annotation | :large_orange_diamond: | Auto-positioned; `spacing`, `gap`, `grid-width/height` not supported |
| `\meipiSetup` | `\眉批设置` | Meipi defaults | :large_orange_diamond: | `font-size`, `color` mapped |
| `\PiZhu` | `\批注` | Floating comment | :large_orange_diamond: | `x`, `y`, `color`, `font-size`; `height`, `grid-width/height` not supported |
| `\pizhuSetup` | `\批注设置` | Pizhu defaults | :large_orange_diamond: | `font-size`, `color` mapped |

## 9. Footnotes

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\Footnote` | `\脚注` | Insert footnote | :x: | |
| `\FlushFootnote` | `\输出脚注` | Flush buffered footnotes | :x: | |
| `\footnoteSetup` | `\脚注设置` | Footnote config | :x: | |
| `\ResetFootnoteCounter` | `\重置脚注计数` | Reset footnote counter | :x: | |

## 10. Metadata

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\metadataSetup` | `\元数据设置` | Document metadata | :x: | |
| `\title` | — | Book title | :white_check_mark: | Displayed in banxin |
| `\publisher` | `\出版商` | Publisher name | :x: | |
| `\ChapterMarker` | `\章节标记` | Chapter marker | :x: | |
| `\chapter` | — | Chapter title | :white_check_mark: | Displayed in banxin, resets page counter (counter not impl) |

## 11. Punctuation

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\punctSetup` | `\标点设置` | Punctuation config | :x: | `punct-style`, `punct-squeeze`, `punct-hanging`, `kinsoku` |
| `\大陆标点风格` | `\DaLuBiaoDianFengGe` | Mainland punct style | :x: | |
| `\台湾标点风格` | `\TaiWanBiaoDianFengGe` | Taiwan punct style | :x: | |

## 12. Guji (Classical Texts) Templates

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\gujiSetup` | `\古籍设置` | Load preset template | :white_check_mark: | `template` param supported |
| `\defineGujiTemplate` | `\定义古籍模板` | Define custom template | :x: | |

## 13. Judou (Sentence Marks)

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\judouSetup` | `\句读设置` | Judou config | :x: | `judou-pos`, `judou-size`, `judou-color`, `punct-mode` |
| `\JudouOn` | `\开启句读`, `\句读模式` | Enable judou mode | :white_check_mark: | |
| `\JudouOff` | `\关闭句读`, `\正常标点模式` | Disable judou mode | :white_check_mark: | |
| `\NonePunctuationMode` | `\无标点模式` | Remove all marks | :white_check_mark: | |
| `\NormalPunctuationMode` | `\正常标点模式` | Standard punctuation | :white_check_mark: | Same as JudouOff |
| `\JudouPunctuationMode` | `\句读模式` | Classical marks mode | :white_check_mark: | Same as JudouOn |

## 14. Banxin (Running Headers)

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\banxinSetup` | `\版心设置` | Banxin config | :large_orange_diamond: | `width`, `font-size` mapped; `banxin-upper-ratio`, `banxin-divider`, `chapter`, `page-number` sub-params not supported |

## 15. Decorations

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\EmphasisMark` | `\圈点`, `\着重号` | Emphasis dot | :white_check_mark: | CSS `text-emphasis` |
| `\decorate` | `\装饰` | Generic decoration | :large_orange_diamond: | Parsed; `char`, `color`, `xoffset` params not rendered |
| `\ProperNameMark` | `\专名号`, `\Underline`, `\下划线` | Proper name underline | :white_check_mark: | CSS `text-decoration: underline` |
| `\BookTitleMark` | `\书名号`, `\WavyUnderline`, `\波浪线` | Book title wavy line | :white_check_mark: | CSS `text-decoration: underline wavy` |
| `\fix` | `\改` | Correction mark | :white_check_mark: | CSS `text-decoration: line-through` |
| `\LineMark` | `\线标` | Generic line mark | :x: | `type`, `color`, `offset`, `amplitude` |

## 16. Classical Text Layouts

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\begin{TitlePage}` | `\begin{书名页}` | Classical title page | :x: | |
| `\begin{SinglePage}` | `\begin{单页}` | Half-page mode | :x: | |
| `\begin{Cover}` | `\begin{封面}` | Cover page | :x: | |
| `\条目` | `\TiaoMu`, `\條目` | Table-of-contents entry | :white_check_mark: | Level-based indentation |

## 17. Seals

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\YinZhang` | `\印章` | Overlay seal image | :large_orange_diamond: | Basic positioning; `page` param not supported |

## 18. Document Structure

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\documentclass` | — | Document class + template | :white_check_mark: | Template extracted |
| `\begin{document}` | — | Document body | :white_check_mark: | |
| `\begin{列表}` | — | List environment | :white_check_mark: | `\item` grouping |

## 19. Fonts (Not Applicable)

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\ApplyAutoFont` | `\应用自动字体` | Auto-detect fonts | :no_entry: | Browser handles fonts |
| `\DeclareFontFallback` | `\声明字体递补` | Font fallback chain | :no_entry: | Use CSS font-family |
| `\setfontfamily` | `\设置字体族` | Set font family | :no_entry: | Use CSS |
| `\setmainfont` | `\设置字体` | Set main font | :no_entry: | Parsed and ignored |

## 20. Debug (Not Applicable)

| Command | Aliases | Description | Status | Notes |
|---------|---------|-------------|--------|-------|
| `\LtcDebugOn` | `\开启调试` | Enable debug | :no_entry: | Parsed and ignored |
| `\LtcDebugOff` | `\关闭调试` | Disable debug | :no_entry: | Parsed and ignored |
| `\LtcShowFrame` | `\显示边框` | Show text boundary | :x: | Could implement as CSS debug overlay |
| `\LtcShowGrid` | `\显示网格` | Show coordinate grid | :x: | Could implement as CSS debug overlay |

## 21. Ignored Commands

These commands are parsed and silently ignored (they have no web equivalent):

| Command | Reason |
|---------|--------|
| `\usepackage` | Package loading is implicit |
| `\RequirePackage` | Same |
| `\pagestyle` | No PDF page styles |
| `\noindent` | Handled differently |
| `\par` | Paragraph breaks via blank lines |
| `\relax` | TeX internal |
| `\ignorespaces` | TeX internal |
| `\definecolor` | Use CSS colors |
| `\AddToHook` | TeX hook system |

---

## Implementation Summary

| Category | Total | :white_check_mark: | :large_orange_diamond: | :x: | :no_entry: |
|----------|-------|-----|------|-----|------|
| Page Setup | 5 | 0 | 1 | 2 | 2 |
| Content Area | 4 | 2 | 1 | 1 | 0 |
| Styling | 2 | 0 | 0 | 2 | 0 |
| Columns & Text Flow | 5 | 0 | 1 | 4 | 0 |
| Text Boxes | 6 | 4 | 2 | 0 | 0 |
| Paragraphs & Indent | 11 | 9 | 1 | 1 | 0 |
| Annotations | 8 | 6 | 2 | 0 | 0 |
| Floating Annotations | 4 | 0 | 4 | 0 | 0 |
| Footnotes | 4 | 0 | 0 | 4 | 0 |
| Metadata | 4 | 2 | 0 | 2 | 0 |
| Punctuation | 3 | 0 | 0 | 3 | 0 |
| Guji Templates | 2 | 1 | 0 | 1 | 0 |
| Judou | 6 | 5 | 0 | 1 | 0 |
| Banxin | 1 | 0 | 1 | 0 | 0 |
| Decorations | 6 | 4 | 1 | 1 | 0 |
| Classical Layouts | 4 | 1 | 0 | 3 | 0 |
| Seals | 1 | 0 | 1 | 0 | 0 |
| Document Structure | 3 | 3 | 0 | 0 | 0 |
| Fonts | 4 | 0 | 0 | 0 | 4 |
| Debug | 4 | 0 | 0 | 2 | 2 |
| **Total** | **91** | **37** | **15** | **27** | **8** |
