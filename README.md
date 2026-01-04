# Localleaf

Localleaf 是一个本地版的 [Overleaf](https://www.overleaf.com) 替代方案，旨在提供一个轻量级、平台无关的 LaTeX 开发环境，同时尽量减少对宿主系统的污染。协作功能通过 [VS Code](https://code.visualstudio.com) 实现。

<img src="assets/screenshot.png" alt="Localleaf 中正在编辑项目的截图">
<p align="center">
  图 1：在 Localleaf 中编辑项目的界面截图。
</p>

## 功能特性

- **平台无关：**
  运行在 [Podman](https://podman.io) 容器中，避免污染宿主操作系统环境。

- **容器化的 LaTeX 环境：**
  以最少的配置即可构建和管理 LaTeX 编译环境，部署简单。

- **VS Code 集成：**
  专为在 VS Code 中使用而设计，提供流畅的 LaTeX 开发体验。使用 [LaTeX Workshop](https://github.com/James-Yu/LaTeX-Workshop) 扩展进行编辑与编译和 [Live Share](https://github.com/microsoft/live-share) 实现实时协作开发

## 前置条件

* **Podman：**
  用于容器管理。请确保你的系统已安装 [Podman 安装文档](https://podman.io/docs/installation)

* **VS Code：**
  推荐作为主要的开发与协作编辑器。

## 安装与配置

1. 构建 LaTeX 环境。运行以下脚本来编译容器化的 LaTeX 环境：

   ```bash
   bash scripts/build.sh
   ```

2. 在 VS Code 中打开项目。安装 LaTeX Workshop 扩展，以启用 LaTeX 编辑与编译功能。

3. （可选）格式化 LaTeX 代码。如果你需要对 LaTeX 文件进行代码格式化，推荐使用 [tex-fmt](https://github.com/WGUNDERWOOD/tex-fmt)

## 使用方法

- 使用 VS Code 像平常一样编辑 LaTeX 文件。
- 直接在 VS Code 内部进行文档编译与预览。
- 通过 VS Code 的远程开发与协作功能进行实时协作。

## 参与贡献

欢迎贡献代码！请先 fork 本仓库，完成修改后提交 Pull Request。

## 许可证

本项目采用 MIT License 进行许可。详情请参见 [LICENSE](LICENSE) 文件。
