# vanilla-press-repo 维护说明

这个仓库是 `vanilla-press` 的 monorepo，用于同时维护核心包、npm create 脚手架和官网文档。

## 目录架构

```text
vanilla-press-repo/
├── docs/                         # 网站 Markdown 文档，只放页面内容
├── assets/                       # 网站静态资源，构建时复制到 dist/public/
├── vp/
│   ├── config/                   # 网站配置，也是 starter 模板配置源
│   ├── layouts/                  # 网站自定义布局，也是 starter 模板布局源
│   └── components/               # 网站自定义组件，也是 starter 模板组件源
├── packages/
│   ├── vanilla-press/            # 核心构建器、运行时、内置布局和 CLI
│   └── create-vanilla-press/     # npm create 脚手架
└── scripts/
    └── sync-create-template.js   # 将 docs/ 和 vp/ 同步到脚手架模板
```

## 维护命令

在仓库根目录使用 `package.json` 中 `packageManager` 指定的 pnpm 版本执行以下命令。

- `pnpm install` 安装整个工作区的开发依赖。
- `pnpm run fix` 执行格式检查和修复。
- `pnpm run build` 打包官网，读取 `docs/`、`vp/` 和 `assets/`，输出到 `dist/`。
- `pnpm run dev` 启动官网本地预览服务，监听 `docs/`、`vp/` 和 `assets/` 并自动刷新页面。
- `pnpm run check` 执行格式、lint 和类型检查。
- `pnpm run test` 运行核心包测试。
- `pnpm run sync:create-template` 把根目录 `docs/` 和 `vp/` 同步到 `packages/create-vanilla-press/template/`。
- `pnpm run build:packages` 编译核心包发布产物。

## 发布

```bash
pnpm --filter vanilla-press publish
pnpm --filter create-vanilla-press publish
```
