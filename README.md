# my-docs

开源软件开发课程实验七：使用 MkDocs 构建静态技术文档站，并通过 GitHub Actions 自动部署到 GitHub Pages。

- 网站地址：https://xtothec.github.io/my-docs/
- 文档源文件：`docs/` 目录（index.md、about.md、guide.md、api.md）
- 站点配置：`mkdocs.yml`
- 自动部署工作流：`.github/workflows/deploy.yml`（推送 main 分支后构建 site 目录并部署到 gh-pages 分支）
