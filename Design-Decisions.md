# 设计决策与已知边界

这一页解释「为什么是这样」——尤其是与官方行为或标准语法不同的地方。它们是决策，不是缺陷。

## `$` 永远是货币符

标准 markdown 数学扩展普遍使用 `$x$` 作为内联公式。本库**刻意不用**：业务文本（财报、价格、预算）里 `$` 是货币符号，把 `$24.4B` 误判为公式是真实事故。因此：

- 内联公式用 `$$…$$`，块公式用换行包裹的 `$$`
- 输入 `$` / `$$` 永远只产生文本，`$24.4B$` 也不是公式
- 导出时货币 `$` 转义为 `\$`

已拍板保持现状。公式只能从工具栏「更多」菜单插入，无打字快捷方式。

## 付费组件不进入 MIT 包

Tiptap 官方 UI 组件分免费与付费（[对照清单](https://github.com/CatsInJune/tiptap-markdown-react#readme)见 README 说明；判定方法：付费组件的注册接口返回 401 / npm 上不存在）。本库的应对分三类：

1. **免费部分直接使用**：表格的增删/表头/合并命令、`ImageUploadNode` 交互、查找替换官方扩展、`text-align`
2. **付费/不存在的自研替代**：表格悬停手柄（官方 `table-node` 是付费组件，且拖拽重排逻辑在其内部源码里）、图片悬停对齐条（官方 `image-align-button` 付费）、图片图注（`extension-figure` 在 npm 上不存在）
3. **「移植逻辑，不 vendor 代码」**：`LinkPopover` 按官方 MIT 组件的逻辑重写，无 Tailwind、无额外运行时依赖，并顺带修了官方实现里的两个 bug（被拒地址仍改动正文、改链接文字被换成地址）

第三方内容（Lucide 图标、Tiptap UI 组件逻辑、KaTeX 样式与字体）的署名见 [THIRD_PARTY_LICENSES.md](https://github.com/CatsInJune/tiptap-markdown-react/blob/main/THIRD_PARTY_LICENSES.md)。

## GFM 没有 colspan，所以不暴露合并单元格

`mergeCells` / `splitCell` 产生的合并结构在 GFM 里无处安放（导出为 `| 1<br>2 |`），重新加载必然丢结构。所以工具栏刻意不提供这两个命令，只提供**清空内容**（保留单元格，表头不会降级为数据行）和**重置单元格样式**。

## 依赖精确锁版本（不带 `^`）

所有 `@tiptap/*` 依赖使用精确版本号。原因：pnpm 宿主项目里，caret 范围可能解析到与宿主锁文件不一致的小版本，ProseMirror 插件状态跨小版本可能不兼容（0.19.1 的教训）。新增依赖后自查 `package.json`。

## 「只在用到时」才写 HTML

图片缩放/对齐/图注、段落样式没有 markdown 语法，但库不因此把所有内容 HTML 化：**只有该样式真的被设置时**才导出 `<img …>` / `<p style>`，未触碰的内容永远保持原生 markdown。这样 GitHub 等其他渲染器净化 `style` 时丢的是装饰，不是内容。详见[Markdown 往返规则](Markdown-Round-Trip)。

## 工具栏显隐与点击能力分开

按钮出不出现只看 `groups` 和 `hidden`，不看有没有上传、查找或历史回调。

- 不传 `groups` 时用 `defaultToolbarGroups`。`hidden` 从这份默认清单里划掉内置 id。空组连分隔线一起消失。
- 传了 `groups` 就整栏替换，顺序是拍平后的数组，组与组之间一条竖线。`{ more: [...] }` 是唯一的「更多」。
- `image`、`search`、`history` 不在默认清单里。只传 `onImageUpload` / `onSearch` / `onHistory` 不会出现按钮。写进布局但没有回调时，按钮仍渲染，点击没有反应。
- 下拉内部（标题级别、字号、对齐、编号格式、上下标）不能单独关，要关就关整颗按钮。
- `showImport` / `showFullscreen` 已删除。全屏钩子是否生效，看解析后的布局里还有没有 `fullscreen`。

已在 1.12.0 发布。复制走的 `groups` 不会自动获得以后新增的按钮；不传 `groups`、只用 `hidden` 的宿主会在默认清单更新时看到新按钮。

## 版本对比不使用付费 Compare

历史正文是宿主按需交来的 Markdown，库里没有 Yjs 步骤，因此不接 Tiptap 的付费 Compare / Snapshot。

- 面板关着时不读取当前全文
- 打开后先显示选中的那一版，差异空闲时再标上；切到另一版会取消上一次
- 原文相同就视为同一版。只有表格空格这类差异才做规范化，并缓存结果
- 没改过的块直接跳过。改过的块按词比较，中文按词而不是按字。一段被整个改写时整块替换
- 代码块、表格、图表整块比较
- 高亮画在选中版上：插入是装饰，删除是插在对应位置的删除线

已在 1.12.3 发布。对外可见的耗时见 [版本历史](Changelog)。

## UI 自绘、零 UI 框架

工具栏、调色板、代码块、目录、表格手柄、图片工具条、公式编辑、链接浮层都是包内自绘（Radix primitives + 内联 SVG），主题通过 `--tmr-*` CSS 变量暴露。中英文文案内置，语言由 `<TiptapConfigProvider>` 统一提供；组件不接受各自的 `locale`，也没有 `labels` prop。

## 就地交互归编辑器，语言只有一个入口

表格悬停手柄、图片工具条、公式点击编辑属于编辑器行为，随 `<MarkdownWysiwygEditor>` 挂载；`<EditorToolbar>` 只负责工具栏本身。这样没挂工具栏的宿主也有完整的就地编辑能力，同时不会出现两套手柄。

语言是全局配置，不是单组件参数：外层 `<TiptapConfigProvider locale="zh">` 设置一次，编辑器、工具栏、预览、阅读页和就地交互统一切换。自建 Editor 管线未发布语言时，导出的就地组件回落到最近的 Provider；需要局部不同语言时，在子树再包一个 Provider。

已在 1.20.0 发布；迁移说明见 [版本历史](Changelog)。
