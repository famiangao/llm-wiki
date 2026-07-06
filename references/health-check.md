# 健康检查

用于 `wiki-health-check`。

## 检查项

检查并报告：

1. `projectWiki/index.md` 是否存在。
2. `projectWiki/wiki/index.md` 是否存在。
3. `projectWiki/index.md` 是否包含知识库说明和基础分类。
4. `projectWiki/index.md` 内的知识库说明是否需要更新。
5. `projectWiki/index.md` 的基础分类是否覆盖 `wiki` 下的一级文件夹。
6. `wiki/index.md` 是否遗漏 wiki 文档。
7. `wiki/index.md` 中的链接是否失效。
8. wiki 文档引用的 raw 文件是否存在。
9. raw 文档引用的 `raw/assets` 文件是否存在。
10. `raw/assets` 中是否存在未被 raw 文档引用的文件。
11. raw 中是否存在未整理进 wiki 的内容。
12. 是否存在孤立 wiki 文档。
13. 是否存在冲突说明未处理。
14. 是否存在状态为 `待确认` 的内容，并列出每个待确认问题。
15. log 中是否缺少对应变更记录。

## 输出要求

- 不要自动合并冲突。
- 除非用户明确要求修复，否则健康检查阶段不要静默修改 wiki 文件。
- 按严重程度分组输出：先结构/链接问题，再来源覆盖问题，再冲突和待确认项。
- 报告 projectWiki 文件时，使用相对于当前工作目录的 Markdown 链接。