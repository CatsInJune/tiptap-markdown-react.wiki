# tiptap-markdown-react Wiki

一个 Markdown 优先的所见即所得编辑器 + 阅读器套件（基于 [Tiptap v3](https://tiptap.dev)）：**Markdown 进，Markdown 出**——外加目录、客户端预览、服务端（RSC/SSR）阅读渲染。无 UI 框架依赖，通过 CSS 变量主题化。

第一次接入编辑器，可以从 [MDKit 中文文档的快速开始](https://mdkit.cn/#/docs/quickstart)安装依赖、加载样式，并在页面上试用编辑器。这个 Wiki 收录 Markdown 往返规则、架构、性能与设计决策。

## 使用 MDKit 文档站

- 按任务阅读左侧的中文指南，或用「搜索文档」（⌘K / Ctrl+K）查找组件、章节与 API。想先看交互效果，可以打开[交互演示](https://mdkit.cn/#/demos)。
- 核对属性、方法和导出入口时，可查阅 [API 参考](https://mdkit.cn/#/api)。正文末尾的「在 GitHub 编辑此页」打开对应源文件；若显示「在 GitHub 建议修改」，则会打开带页名和源文件路径的 Issue 草稿。
- 已启用匿名评价的页面提供「有帮助」和「需改进」。点击即提交，之后可以改选；选择「需改进」还可补充原因。需要维护者回复的问题，请提交 [GitHub Issue](https://github.com/CatsInJune/tiptap-markdown-react/issues)。

## 文档地图

| 页面 | 内容 |
| --- | --- |
| [Markdown 往返规则](Markdown-Round-Trip) | 哪些语法原生往返、哪些走 HTML、哪些刻意偏离标准 |
| [架构与入口](Architecture-and-Entries) | 三个入口的加载边界、服务端渲染管线、共享 tokenizer |
| [性能与基准](Performance) | 长文档基准的方法、当前数据与复现命令 |
| [设计决策与已知边界](Design-Decisions) | 为什么 `$` 是货币符、为什么没有合并单元格、付费组件边界 |
| [版本历史](Changelog) | 每个发布的变更摘要 |
| [发布与贡献](Release-Process) | 构建、测试、发版流程与依赖规则 |

## 快速链接

- [npm: tiptap-markdown-react](https://www.npmjs.com/package/tiptap-markdown-react)
- [README（英文安装说明与 API 表）](https://github.com/CatsInJune/tiptap-markdown-react#readme)
- [MDKit 文档站的 GitHub Pages 镜像](https://catsinjune.github.io/tiptap-markdown-react/)
- [问题反馈](https://github.com/CatsInJune/tiptap-markdown-react/issues)

## 使用前最该知道的三件事

1. **三个入口不要混用**：编辑器用 `tiptap-markdown-react`，服务端渲染用 `./server`，阅读页用 `./reader`。同一客户端 bundle 里混用 `.` 与 `./server` 会抛 `Duplicate use of selection JSON ID cell` —— 详见[架构与入口](Architecture-and-Entries)。
2. **公式语法刻意偏离标准**：内联公式是 `$$E = mc^2$$` 而不是 `$x$`，单个 `$` 永远是货币符——详见[设计决策](Design-Decisions)与[往返规则](Markdown-Round-Trip)。
3. **样式只在用到时才写 HTML**：图片缩放/对齐/图注、段落样式没有 markdown 语法，导出为 HTML 标签，但未触碰的内容永远保持原生 markdown——详见[往返规则](Markdown-Round-Trip)。
