# 物理学家的张量与群论导论：中文在线阅读

Nadir Jeevanjee《An Introduction to Tensors and Group Theory for Physicists》（Second Edition，Springer，2015）中文译文。

在线阅读：https://gengyunmaster.github.io/tensors-and-group-theory/

## 本地预览

需要 Python 3.12 或兼容版本。

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/mkdocs serve
```

打开终端显示的本地地址。修改 Markdown、样式或配置后，页面会自动刷新。

## 构建

```bash
.venv/bin/mkdocs build --strict
```

静态页面生成在 `site/`。网站使用 MkDocs Material 提供响应式布局和亮暗主题，使用 MathJax 渲染 LaTeX 公式。

正文位于 `docs/`，图片位于 `docs/assets/`。新增或调整章节时，需要同步更新 `mkdocs.yml` 中的 `nav`。

推送到 `main` 分支后，`.github/workflows/deploy.yml` 会自动构建并部署到 GitHub Pages。
