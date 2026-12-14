# PlanTalk

PlanTalk 的项目网页，初始内容复制自 [TargetMatte](https://github.com/WeiranJia/TargetMatte) 的提交 `ccab0c2`。原页面的正文、版式和素材都已保留，可在此基础上修改。网站通过 GitHub Actions 发布到 [GitHub Pages](https://weiranjia.github.io/PlanTalk/)。

## 编辑网页

- `src/paper.mdx`：修改文件开头的 `title`（浏览器标签标题）和 `<Header>`（页面大标题、作者和链接），用 Markdown 编写正文。
- `src/assets/`：放论文图片和视频。在 `paper.mdx` 顶部导入文件，然后用 `Picture` 或 `Video` 组件显示。
- `src/components/Header.astro`：调整页首大标题的字体、行高和布局。
- `src/styles/global.css`：调整页面全局样式。

## 本地预览与发布

使用 Node.js 24 或更新版本。在项目目录运行：

```powershell
npm ci
npm run dev
```

用浏览器打开终端显示的预览网址。依赖安装完成后，每次预览只需运行 `npm run dev`。

发布前运行 `npm run build`。确认改动后执行 `git add .`、`git commit -m "Update PlanTalk page"`、`git push`。推送到 `main` 后，GitHub Actions 会自动部署。也可以直接在 GitHub 编辑 `src/paper.mdx` 并提交到 `main`。

## 模板来源

基于 [Roman Hauksson-Neill 的 Astro 学术项目页模板](https://github.com/RomanHauksson/academic-project-astro-template)，模板采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可。
