# 智能浏览器

AI 驱动的自动化隐身浏览器智能体，支持可视化接管与 MCP 接入。

上游 https://github.com/browser-use/browser-use

提交 6cc0b70b6d20d43d41d20fd9c30e4e4888c78feb

镜像 embed:web@sha256:6de66436dcfb2d2fdd9c83deb3b8c171e27df6854ae9c32a30f1c9f8a3014035

发布策略：接入 `lazycat-action` 自动检查上游更新、构建 `.lpk` 并按配置提交商店审核（`.github/workflows/update.yml`）。

本地构建命令为 `lzc-cli project build`。
