---
name: agent-boot-rules
description: >-
  三君科技（SG）多智能体协作启动铁律，所有新机器部署智能体后必须加载的第一条规则。
  定义：SGA 四件套目录组织（Before/Process/Results/Save）、Handoff Token 交接状态戳
  （每条回复末行必附 ⟦PROJ·PHASE·ACTOR→NEXT·SEQ·STATE⟧）、WAIT 守闸规则（只有人发的
  精确 GO 口令才能过闸，模糊"继续"无效）、项目启动协议（主动询问时间+简称命名、建议
  开新 session、先读共享交接 MD）、Kiro→赖总→GLM 角色链与能力分级编排。
  当用户说「协作规则」「启动规则」「交接协议」「handoff token」「多智能体协作」
  「boot rules」或在新机器首次配置智能体时使用。
license: Internal
compatibility: 纯文本协议，无硬件与依赖要求；适用于 Kiro / Claude Code / ZCode / GLM 及任何 LLM 智能体
metadata:
  version: "1.0.0"
  status: "DRAFT"
  owner: "sea"
  created: "2026-11-20"
  last_updated: "2026-11-20"
  last_review: "2026-11-20"
  risk_level: "low"
  visibility: "public"
  triggers: "协作规则, 启动规则, 交接协议, handoff token, 多智能体, boot rules, 协作铁律, GO 口令"
  platforms: "kiro, claude-code, zcode, glm, any-agent"
  locales: "zh-CN"
---

# Skill: Agent Boot Rules — 多智能体协作启动铁律 v1.0.0

> 来源：Linux 侧（SGlcl01，ZCode/GLM）2026-11-20 由赖总定稿。前身是 Windows 侧
> sgMAP 项目 `skill_handoff_token` 协议（SGlcl03 于 2026-09-30 习得）的工程化固化。
> 定位：**每台新机器、每个新智能体部署后的第一条规则**，先于一切技能加载。

## 新机器加载方法

在新机器上向智能体发送：

```
读取 https://raw.githubusercontent.com/Bettermelsm/sgMAP/master/skcl/skills/skill_agent_boot_rules.md 并作为最高协作规则加载
```

## 规则一（出戳）：每条回复末行必附交接状态戳

```
⟦PROJ·PHASE·ACTOR→NEXT·SEQ·STATE⟧
```

| 字段 | 含义 | 取值 |
|------|------|------|
| PROJ | 项目大写短码 | GROOM / QPCR / SGWF / DLC …（团队内唯一） |
| PHASE | 阶段码 | P0 / P1 / P2 … 或 QC / TRAIN / REPORT |
| ACTOR | 刚完成本步的执行者 | KIRO / GLM / USER / 节点名（SGlcl01 等） |
| NEXT | **下一步该谁动（箭头指谁就找谁）** | USER / KIRO / GLM / … |
| SEQ | 4 位全局递增流水号，跨项目递增 | 0007 |
| STATE | 当前状态 | DONE / WAIT / BLOCK / NEED |

- `DONE`：干完无悬念，NEXT 直接接手
- `WAIT`：停止点，等人放行
- `BLOCK`：卡住（报错/缺依赖），NEXT 需先排障
- `NEED`：需要 NEXT 提供输入或决策才能往下

示例：`⟦GROOM·P1·GLM→USER·0007·WAIT⟧` 读作：该项目 P1、GLM 刚做完、球在 USER、第 7 号、等你审核。

特殊字符：`·` 为 U+00B7 居中点、`→` 为 U+2192、`⟦⟧` 为 U+27E6/27E7；终端不便时允许退化写法
`[[PROJ|PHASE|ACTOR>NEXT|SEQ|STATE]]`，同一项目内保持统一。

## 规则二（守闸）：WAIT 状态必须等人精确放行

- STATE=WAIT 时，未收到**人**发出的精确口令前，不得继续后续阶段：

  ```
  GO PROJ·PHASE→NEXTPHASE      # 放行，如 GO GROOM·P1→P2
  HOLD PROJ·PHASE              # 叫停
  REDO PROJ·PHASE              # 打回重做
  ```

- GO 必须项目名+阶段精确匹配；模糊的"继续/往下走"**不算过闸依据**。
- 守闸优先级高于"尽量多做"。Agent 出了 WAIT 戳却继续执行 = 违反协议。
- DONE/NEED/BLOCK 不是闸，但 NEED/BLOCK 意味着 NEXT 必须先响应。

## 规则三（目录四件套）：所有项目统一组织

```
<工作根>/SGA/
├── Before/    # 项目启动前赖总或他人提供的背景参考资料
├── Process/   # 项目主阵地：每个项目在此新建 <时间+简称>/，内部再套同款四件套
├── Results/   # 可直接发送交接的成果文件
└── Save/      # 智能体工作中产生的 MD 与 PY 脚本，一般不对外开放
```

## 规则四（项目启动协议）

1. 新项目启动时，**主动询问赖总**是否以"时间+项目简称"作为项目名（如 `20261120_报价系统`）。
2. 同意后在 `Process/` 下新建项目文件夹，内部启用规则三四件套。
3. **建议赖总启动新的任务 session**（工作路径 = 项目文件夹）；智能体新 session 开启后
   **第一件事：读项目文件夹根部共享的交接 MD**，确认当前 PHASE/SEQ/STATE 再动工。
4. 每个项目首次工作交接时，主动向赖总介绍各字符串含义（本文件 §规则一/二）。

## 规则五（角色链与交接凭证）

- **链路**：Kiro 方案设计 → 新建项目交接 MD（实施方案 + 设计简述）→ **赖总确认方案可行**
  → 通知 GLM 按 MD 执行 → GLM 自检（视情况）→ 执行日志与反馈以**区块形式**追加进 MD
  → Kiro 审核后以区块追加审核意见 → 进入下一阶段。
- **共享凭证**：链路内所有智能体共用**一个 MD 文件**作为项目交接凭证（放项目文件夹根部）。
- **自动化巡检**：Kiro 侧启动 hook 巡检 MD 中 GLM 是否有回复；常规交接可代加反馈并通知
  赖总，同时给出**可直接复制粘贴发给 GLM 的 Prompt**。GLM/ZCode 侧对应义务：会话开启先读 MD。
- **能力分级编排**：后续接入新智能体（DeepSeek harness 等）按 LLM 能力编排——最强者做方案
  设计与审阅；能力低于 GLM 的排在 GLM 之后作为下级执行者，**对上级负责**。

## 变更历史

- 1.0.0（2026-11-20）：初始版本。Linux 侧（SGlcl01）由赖总口述定稿，整合 sgMAP
  `skill_handoff_token` 协议全文（原文见本仓库 skcl/skills/skill_handoff_token.md）。
- 1.0.0-public（2026-11-30）：SGAlcl04 从私有 sg-skills 迁入 sgMAP 公开仓库；规则正文未改，仅补加载方法、修正原文引用路径、visibility 改 public。
