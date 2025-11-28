# JSON Editor (Vite + Vue 3 + TS)

一个开箱即用的 JSON 编辑器，默认读取仓库 `temp/` 目录下的模板 JSON 文件，并通过第三方库 **jsoneditor** 进行树状展示与编辑。支持创建新文件、导入现有 JSON、实时预览与下载结果，并可通过 GitHub Actions 自动部署至 GitHub Pages。

## 功能特性

- 模板中心：自动加载 `temp/` 目录内的 `.json` 模板，侧边栏一键切换。
- 第三方 JSON 编辑器：基于 [jsoneditor](https://github.com/josdejong/jsoneditor)，提供树状编辑、导航栏与状态栏。
- JSON 导入/导出：支持本地文件导入、新建空白 JSON，以及一键下载当前编辑内容。
- 实时预览：右侧同步渲染格式化后的 JSON 文本，方便复制与校验。
- GitHub Pages 部署：内置 CI 工作流，推送到 `main` 后自动构建与发布。

## 快速开始

```bash
npm install
npm run dev
```

访问 `http://localhost:5173/` 查看效果。

## 构建与预览

```bash
npm run build
npm run preview
```

## GitHub Pages 部署

1. 确保仓库名称为 `json-editor`（或在 `vite.config.ts` 中将 `base` 改成 `/<your-repo>/`）。
2. 打开仓库的 `Pages` 功能（settings → Pages → Build and deployment → GitHub Actions）。
3. 推送到 `main` 分支后，`.github/workflows/deploy.yml` 会自动触发：
   - 安装依赖 & 运行 `npm run build`
   - 将 `dist/` 上传为 Pages 产物
   - 发布到 GitHub Pages

## 自定义模板

在根目录 `temp/` 中添加任意 `.json` 文件即可自动出现在模板列表。例如：

```json
{
  "name": "template-basic",
  "enabled": true,
  "items": [
    { "id": 1, "label": "First" }
  ]
}
```

提交后重新运行或刷新页面即可看到新的模板项。
