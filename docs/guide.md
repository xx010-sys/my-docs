# 指南

本章介绍文档站点的使用与维护方法。

## 本地预览

使用命令：
`python -m pip install mkdocs-material`

`python -m mkdocs serve`

浏览器访问 http://127.0.0.1:8000 即可预览。

## 构建静态文件

`python -m mkdocs build`

构建结果生成在 site 目录中。

## 修改与发布

修改 docs 目录中的 Markdown 文件后提交并推送到 main 分支，
GitHub Actions 会自动重新构建并部署网站。

---

- 班级：计算机科学与技术24计科3班
- 姓名：谢鑫
- 学号：202403050339
