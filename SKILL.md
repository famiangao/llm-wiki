---
name: project-wiki
description: 维护项目级 projectWiki 知识库，使用 raw 原始来源、wiki 整理知识双层结构，让项目知识持续沉淀、可查询。用户使用 wiki-init、wiki-add、wiki-add-content、wiki-query、wiki-query-add、wiki-health-check 命令时触发。
---

# Project Wiki

使用此 skill 维护项目知识库。核心模式来自 LLM Wiki：`raw` 保存不可变原始来源，`wiki` 保存持续维护的知识整理结果，让知识不是每次查询时重新拼凑，而是持续累积成可复用资产。

## 核心规则

- 将 `projectWiki/raw` 视为只追加的原始来源层。不要删除或修改已有 raw 文件,`raw`不要引用本地文件，本地文件必须拷贝到`raw`内。
- 将 `projectWiki/wiki` 视为整理后的知识层。可以新增和更新 wiki 页面。
- `projectWiki/index.md` 维护知识库概述和一级分类地图，`wiki/index.md` 维护具体 wiki 文档索引。
- 回答问题时必须优先读取 `projectWiki/wiki`，不要直接从 `raw` 拼最终答案。
- projectWiki 内所有文件引用都使用相对路径（以 ./ 开头），并用 Markdown 链接写清楚。

## 执行流程

1. 识别用户要执行的命令；如果用户没有明确命令，就根据语义选择最接近的命令。
2. 只读取当前任务需要的 reference：
   - `wiki-init` 或目录结构问题：读取 [references/structure.md](./references/structure.md)
   - `wiki-add`、`wiki-add-content`、`wiki-query`、`wiki-query-add`、`wiki-archive`：读取 [references/commands.md](./references/commands.md)
   - 创建或更新 wiki 页面：读取 [references/page-template.md](./references/page-template.md)
   - `wiki-health-check`：读取 [references/health-check.md](./references/health-check.md)
3. 编辑前先检查现有 `projectWiki` 文件，避免覆盖用户已有内容。
4. 只做完成当前命令所需的最小修改。
5. 修改后重新读取变更过的索引和目标 wiki 页面，确认链接、状态、来源引用正确。
6. 向用户说明已完成的文件，以及仍需确认的 `待确认` 或 `有冲突` 项。

## 命令映射

- `wiki-init`：用户必须提供知识库用途，否则不执行任何操作。根据用途总结分类规则，创建 `projectWiki` 目录结构，并将用途和分类规则写入 `projectWiki/index.md`。
- `wiki-add`：先把用户提供的来源保存到 `raw`，再整理进 `wiki`。
- `wiki-add-content`：把当前对话中需要沉淀的上下文保存到 `raw`，再整理进 `wiki`。
- `wiki-query`：先读 `wiki/index.md`，再读相关 wiki 页面，并用 wiki 链接回答。
- `wiki-query-add`：先按 `wiki-query` 回答，再把本次问题和有价值结论沉淀回 raw/wiki。
- `wiki-archive`：将需要整体废弃的 wiki 文档移到 `wiki/archived/`，从 `wiki/index.md` 移除索引。
- `wiki-health-check`：检查结构、链接、来源覆盖、冲突、待确认项，不自动合并冲突。

## 维护风格

保持内容事实化、可追溯、少猜测。优先写清楚来源和结论，不做宽泛总结。只要页面标题、摘要、状态、最近更新时间或来源数发生变化，就同步更新 `wiki/index.md`；只要一级分类变化，就同步更新 `projectWiki/index.md`。