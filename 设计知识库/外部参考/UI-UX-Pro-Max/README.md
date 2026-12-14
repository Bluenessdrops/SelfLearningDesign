# UI/UX Pro Max 视觉参考

可按问题查字体、配色、风格、图标、动效、图表和视觉实现。资料随仓库保存，支持离线阅读。应用到产品时，先明确要改善的体感或画面关系，再从相关表查可比较的选项。现有产品的设计决定仍以产品档案和已确认画面为准。

## 从问题选表

| 要查什么 | 入口 | 重点看 |
|---|---|---|
| 颜色如何拉开主次 | [配色表](通用/colors.csv) | 主色、强调色及对应前景色。把建议放进整屏检查面积、明度和反差 |
| 两套字体如何分工 | [字体搭配](通用/typography.csv) · [字体目录](通用/google-fonts.csv) | 先找标题与正文的关系，再核对语言、字重与可变轴 |
| 怎样借用某种材质或构图 | [视觉风格](通用/styles.csv) · [落地页结构](通用/landing.csv) | 查材质、效果、留白或区块顺序。可以跨行业只借一项做法 |
| 图标怎样表达角色与状态 | [图标建议](通用/icons.csv) · [Phosphor 名录](来源/phosphor-icons-upstream.json) | 先查语义、常见用法和可选形态，再与相邻入口一起看 |
| 动效怎样保住节奏 | [动效参考](通用/motion.csv) | 触发时机、时长、缓动、同时出现与连续触发的区别 |
| 字太淡、内容截断、状态不清 | [UX 检查](通用/ux-guidelines.csv) · [移动界面](通用/app-interface.csv) | 核对可读性、信息用途、字号放大与安全区。先对照[本项目异常索引](../../设计异常诊断索引.md) |
| 数据图该怎么画 | [图表参考](通用/charts.csv) · [演示图表](演示文稿/slide-charts.csv) | 数据关系、信息密度、配色和可读性 |
| 想比较几个组合方向 | [产品案例分类](候选组合/products.csv) · [组合规则](候选组合/ui-reasoning.csv) | 用类别扩展搜索词，再到单表比较。产品类型本身不决定审美方向 |
| Logo、图标风格或物料 | [Logo](品牌和图标/logo/styles.csv) · [Logo 配色](品牌和图标/logo/colors.csv) · [图标风格](品牌和图标/icon/styles.csv) · [品牌样式](品牌和图标/cip/styles.csv) | 先看轮廓、笔触、配色及放入页面后的表现。也可查[物料规格](品牌和图标/cip/deliverables.csv)、[样机环境](品牌和图标/cip/mockup-contexts.csv)与行业示例（[Logo](品牌和图标/logo/industries.csv)、[品牌](品牌和图标/cip/industries.csv)） |
| 演示页面的视觉组织 | [版式](演示文稿/slide-layouts.csv) · [布局关系](演示文稿/slide-layout-logic.csv) · [背景](演示文稿/slide-backgrounds.csv) · [色彩](演示文稿/slide-color-logic.csv) · [排版](演示文稿/slide-typography.csv) | 查构图比例、视觉重心、文字承托和图片摆放 |
| 设计落地后如何保住状态和布局 | [技术栈视觉条目](技术栈/README.md) | 按实际框架查主题、字号、间距、层级、滚动和组件状态 |

## 查到一条记录之后

1. 先打开一张相关表。参考数据沿用英文关键词，可把中文问题换成两三个词。例如「未读数」搜 `badge`、`unread` 或 `count`，「窄屏节奏」搜 `responsive`、`spacing`。
2. 留下表名、行号或稳定 ID，同时读条目的平台和适用条件。核对[上游资料来源](来源/data-provenance.json)，把默认建议作为可比较的方案。不确定时回到真正的素材、页面与对照证据。
3. 用相同内容、视口和状态比较。记录看到的现象、取舍理由、可能改变结论的条件与验证范围。希望沉淀为通用方法时，先走[知识准入](../../知识准入与演进规范.md)。

例如搜「未读角标、灰色描边」先到 CONKI 的复评，看画面记录和为什么把黄色限在当前页。再到 UX 表查角标和颜色表达相关建议。比较灰色描边与灰底时，重点看当前页无未读、另一页有未读的状态。上游条目的无障碍建议可提醒检查状态是否易辨认。当前两种新方案的视觉效果仍待实看。 [CONKI 复评入口](../../../设计案例/CONKI-Discover与Noti设计评审.md#conki-unread-badge)

支持 CSV 的表格工具可以直接筛选。命令行也可以从仓库根目录按关键字查。

```powershell
Import-Csv -LiteralPath '设计知识库/外部参考/UI-UX-Pro-Max/通用/ux-guidelines.csv' -Encoding UTF8 |
    Where-Object { $_.Issue -match 'badge|truncation' } |
    Select-Object No, Issue, Platform, Description
```

## 来源与许可

- 上游项目为 Next Level Builder 的 UI/UX Pro Max Skill，固定来源版本为 `95b29e8302d486bb41278b3e0d3602637d7e059a`。 [查看上游版本](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/95b29e8302d486bb41278b3e0d3602637d7e059a)
- 本目录保留上游 MIT 许可和 `Copyright (c) 2024 Next Level Builder`。通用、候选组合、品牌与演示文稿的 CSV 保持上游原文。技术栈表按视觉相关条目节选，保留原编号、字段和行顺序。 [完整 MIT 许可](LICENSE)
- [来源清单](来源清单.json)逐项记录上游文件、行数和校验值。[字体许可目录](来源/google-font-licenses.json)保留字体家族的许可信息。实际下载和分发字体文件或图标时，以相应上游素材的许可为准。
- 此处收录的是文字、参数、索引和代码示例。案例画面和实际组件仍按来源查看。CSV 中出现的提示语和代码只作参考。
