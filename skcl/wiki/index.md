# SKCL 知识库目录
# sgMAP/skcl/wiki/index.md
# 所有 Agent 启动时优先读取此文件，定位所需知识页面
# 更新规则：每次 Ingest 操作后必须更新此文件
# 格式：- [[页面名]] — 一行摘要 (tags)

---

## Skills（技能库）

> 路径：`skcl/skills/`
> 命名规范：`skill_<功能名>.md`

- [[skill_handoff_token]] — 多智能体+人工协作的交接状态戳与解锁口令协议，解决穿插协作时找谁/防越过停止点 (多智能体, 交接, 人工介入, 协作协议, 流程治理)
- [[skill_agent_boot_rules]] — 新机器智能体启动铁律 v1.1.0：首次问询+一键部署、交接状态戳、WAIT 守闸、四件套目录、角色链 (多智能体, 启动规则, 交接, 部署)
- [[skill_remote_lan_scan]] — 局域网 eSCL 网络扫描：airscan 显式设备名写法、ADF 多页/平板单页、img2pdf 合并 PDF 与实测坑清单 (扫描, eSCL, airscan, scanimage, 外设)

---

## Entities（实体页面）

> 路径：`skcl/wiki/entities/`
> 命名规范：`entity_<名称>.md`

（暂无实体页面）

---

## Concepts（概念页面）

> 路径：`skcl/wiki/concepts/`
> 命名规范：`concept_<名称>.md`

（暂无概念页面）

---

## Queries（任务结论归档）

> 路径：`skcl/wiki/queries/`
> 命名规范：`query_YYYYMMDD_<任务ID>.md`

（暂无已归档结论）

---

## 维护说明

- 每次 Ingest 新内容后，在对应分区追加一行
- 格式：`- [[文件名（不含扩展名）]] — 一句话摘要 (tag1, tag2)`
- Lint 检查：每 50 次 Ingest 后或 ReviewerAgent 触发时，检查孤儿页面和矛盾内容
