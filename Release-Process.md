# 发布与贡献

## 本地开发

```bash
npm install          # 或 pnpm install
npm run test         # vitest 单测（含 DOM 测试，happy-dom）
npm run typecheck    # tsc --noEmit
npm run build        # vite build + scripts/split-fonts.mjs 拆字体
```

文档站与交互演示位于 `site/`，基准测试见[性能与基准](Performance)。合并到 `main` 后，GitHub Pages 自动构建镜像。维护者通过[正式站发布工作流](https://github.com/CatsInJune/tiptap-markdown-react/actions/workflows/deploy-mdkit-production.yml)为 mdkit.cn 选择已通过 CI 的提交，并核对[线上版本清单](https://mdkit.cn/release.json)中的提交与发布编号。

## npm 包发版流程

1. **版本号只改 `package.json`**——README 的版本徽标与站点展示自动跟随，不要手工同步别处
2. **release 提交放在 PR 的功能分支上**（`chore(release): x.y.z——摘要`），随 PR 一起合入 `main`
3. 合并后在本地执行 `npm publish`（`prepublishOnly` 钩子会先跑 `build`）
4. npm 包发布后可跳过打标签和创建 GitHub Release 的步骤，版本历史记录在 [Changelog](Changelog) 与 `git log --grep="chore(release)"`。正式站工作流生成的 `mdkit-*` 标签和 GitHub 预发布版本用于定位站点发布包。

## 依赖规则

- 所有 `@tiptap/*` 依赖**精确版本、不带 `^`**（原因见[设计决策](Design-Decisions)）——新增依赖后自查 `package.json` 里的 `@tiptap` 行
- `react` / `react-dom` 是 peer dependencies；Tiptap 与 lowlight 以 transitive dependencies 随包安装，使用者无需单独安装

## 文档分工

| 载体 | 内容 |
| --- | --- |
| [README](https://github.com/CatsInJune/tiptap-markdown-react#readme) | 快速上手 + 完整 API 表（英文） |
| 本 Wiki | 深入文档：往返规则、架构、性能、设计决策（中文） |
| [MDKit 文档站](https://mdkit.cn/) | 中文指南、交互演示、API 参考 |

## 测试约定

- 单元测试与 DOM 测试共存于 `src/`（`.dom.test.tsx` 用 happy-dom）
- 视觉/布局改动没有快照测试；用 headless Chrome 量几何，或走站点预览人工验收
- 涉及 markdown 往返的行为变更必须补往返用例（参见 `src/*.test.ts` 中 `getMarkdown()` 断言的写法）
