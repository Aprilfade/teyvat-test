# 提瓦特旅者档案 · TEST v0.1.0

这是 Aprilfade 个人主页的独立公开测试站，和正式主页仓库隔离。

- 测试地址： https://aprilfade.github.io/teyvat-test/
- 快照来源： [Aprilfade/Aprilfade.github.io](https://github.com/Aprilfade/Aprilfade.github.io/tree/test/v0.1.0)
- 固定版本： TEST v0.1.0
- 部署方式： GitHub Pages + GitHub Actions
- 发布触发：向本仓库 `main` 推送或手动运行 Deploy TEST site 工作流

## 测试范围

包含个人主页、旅行者主视觉、派蒙互动、七国主题、研究档案和移动端布局。此站只用于测试和验收，不替代正式主页。

## 搜索引擎

测试站使用 `noindex, nofollow`，并通过 `robots.txt` 禁止爬取；canonical 保持指向正式主页，避免测试站与正式站竞争索引。

## 部署

在仓库 Settings → Pages 中将 Build and deployment 的 Source 设置为 GitHub Actions。之后每次更新 `main` 都会自动部署到测试地址。
