# 技术栈视觉条目

这些 CSV 从 UI/UX Pro Max 各框架的指南中节选。适用于把设计稿做成界面、核对真实画面和维护组件。对照当前项目使用的框架与版本，按需查一张表。配色、比例和风格取舍仍从产品自己的视觉目标出发。 [返回外部视觉参考](../README.md)

| 平台 | 可查的表 | 对应问题 |
|---|---|---|
| Web 基础与组件 | [HTML + Tailwind](html-tailwind.csv)、[shadcn/ui](shadcn.csv)、[React](react.csv)、[Next.js](nextjs.csv) | 响应式间距、图像和字体、主题色对、组件变体、表单及可访问状态 |
| Web 框架 | [Vue](vue.csv)、[Nuxt](nuxtjs.csv)、[Nuxt UI](nuxt-ui.csv)、[Svelte](svelte.csv)、[Astro](astro.csv)、[Angular](angular.csv)、[Laravel](laravel.csv) | 模板、布局、主题、列表及交互状态 |
| 移动端 | [SwiftUI](swiftui.csv)、[Compose](jetpack-compose.csv)、[React Native](react-native.csv)、[Flutter](flutter.csv) | 字号放大、触控、列表、遮挡、布局和状态切换 |
| 桌面端 | [Avalonia](avalonia.csv)、[JavaFX](javafx.csv)、[PySide6 + QSS](pyside6-qss.csv)、[Uno](uno.csv)、[UWP](uwp.csv)、[WinUI](winui.csv)、[WPF](wpf.csv) | 原生组件、主题、密度、窗口布局、键盘和焦点 |
| 3D | [Three.js](threejs.csv) | 材质、灯光、相机、视口适配和动效 |

举例，做 CONKI Reactions 的已读状态，视觉决定是隐藏黄点并保留一列空间。实现时可查同类框架的布局、字号和组件状态指导，再用长昵称、大字号、窄窗口和已读未读混排检查对齐是否稳定。

各表保留上游分类和行号。数据节选范围与原版校验值可查[来源清单](../来源清单.json)。 [MIT 许可](../LICENSE)
