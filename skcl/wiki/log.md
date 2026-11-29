# SKCL 操作日志
# sgMAP/skcl/wiki/log.md
# 追加式日志，记录所有 Ingest / Query / Lint 操作
# 格式：## [YYYY-MM-DD HH:MM] <操作类型> | <标题>

---

## [2026-06-16 00:00] init | SKCL 知识库初始化

初始化 sgMAP/skcl/ 目录结构：
- 创建 skills/、wiki/entities/、wiki/concepts/、wiki/queries/、raw/
- 创建 AGENTS.md（Sengene 集群节点能力注册表）
- 创建 wiki/index.md（全局知识目录）
- 创建 wiki/log.md（本文件）

## [2026-11-30 01:30] ingest | skill_agent_boot_rules

从私有 sg-skills 迁入 agent-boot-rules，存为 skcl/skills/skill_agent_boot_rules.md，供新机器从公开仓库加载。其他技能仍留在私有仓库。操作人：SGAlcl04。
