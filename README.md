# my-docs

基于 MkDocs + Material 主题构建的个人技术文档站点，通过 GitHub Actions 自动构建并部署到 GitHub Pages。

## 项目结构

```
my-docs/
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── .github/
│   └── workflows/
│       └── deploy.yml
├── mkdocs.yml
└── README.md
```

## 本地预览

```bash
python -m pip install mkdocs-material
mkdocs serve      # 本地预览 http://127.0.0.1:8000
mkdocs build      # 生成静态文件到 site 目录
```

## 部署

推送 main 分支后，GitHub Actions 读取 `.github/workflows/deploy.yml`，自动安装 MkDocs、执行 `mkdocs build`，并将 `site` 目录发布到 `gh-pages` 分支。

网站地址：https://zhangying308.github.io/my-docs/

## 作者

- 班级：24计科6班
- 姓名：张莹
- 学号：202403050611
