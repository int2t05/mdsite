# mdsite

[English](README.md) | 简体中文

[![CI](https://github.com/int2t05/mdsite/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/int2t05/mdsite/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/mdsite)](https://pypi.org/project/mdsite/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

将一个 Markdown 文件夹瞬间变成可浏览的静态网站。`mdsite` 通过临时目录链接直接读取原始文件，不复制也不改写你的源文件。

![mdsite rendering the example Markdown notes as a website](docs/images/mdsite-demo.png)

## 使用方法

先安装 [uv](https://docs.astral.sh/uv/)，然后在你的 Markdown 文件夹中运行：

```powershell
uvx mdsite
```

站点将在 `http://127.0.0.1:8000` 打开，按 `Ctrl+C` 停止。

```powershell
uvx mdsite build
```

该命令会在 `site/` 目录生成静态站点。

## 发布到线上

使用 [GitHub CLI](https://cli.github.com/) 登录一次（`gh auth login`），然后在 Markdown 文件夹中运行：

```powershell
uvx mdsite publish --repo owner/repository --create-repository
```

该命令会在需要时创建公开 GitHub 仓库并通过 GitHub Pages 发布站点。再次运行同一命令即可增量更新站点（无变更时不会产生新提交）。

## 特性

- 原生支持 Markdown、Mermaid 图表与 MathJax 数学公式。
- 首页优先展示根目录的 `README.md` 或 `index.md`，否则自动列出可浏览的文件夹与文档。
- 支持 Python 及常见源码/配置文件（`.py`、`.json`、YAML、TOML、JS/TS、Rust、Go、C/C++ 等）的只读语法高亮与行号展示（最大 1 MiB UTF-8 文件）。
- 源文件始终保留在原目录，需 Python 3.11+。

## 本地开发

```powershell
uv sync --locked --all-groups
uv run ruff check .
uv run python -m unittest discover -s tests
uv build
```

## 许可

[MIT](LICENSE)
