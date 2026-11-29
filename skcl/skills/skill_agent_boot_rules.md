---
name: agent-boot-rules
description: >-
  三君科技（SG）多智能体协作启动铁律，所有新机器部署智能体后必须加载的第一条规则。
  定义：首次启动问询与一键部署（规则零）、SGA 四件套目录组织（Before/Process/Results/Save）、
  Handoff Token 交接状态戳（每条回复末行必附 ⟦PROJ·PHASE·ACTOR→NEXT·SEQ·STATE⟧）、
  WAIT 守闸规则（只有人发的精确 GO 口令才能过闸，模糊"继续"无效）、项目启动协议
  （主动询问时间+简称命名、建议开新 session、先读共享交接 MD）、方案者→用户→执行者
  角色链与能力分级编排。
  当用户说「协作规则」「启动规则」「交接协议」「handoff token」「多智能体协作」
  「boot rules」「重新配置启动规则」或在新机器首次配置智能体时使用。
license: Internal
compatibility: 纯文本协议，无硬件与依赖要求；适用于 Kiro / Claude Code / ZCode / GLM / Hermes 及任何 LLM 智能体
metadata:
  version: "1.1.0"
  status: "DRAFT"
  owner: "sea"
  created: "2026-11-20"
  last_updated: "2026-11-30"
  last_review: "2026-11-30"
  risk_level: "low"
  visibility: "public"
  triggers: "协作规则, 启动规则, 交接协议, handoff token, 多智能体, boot rules, 协作铁律, GO 口令, 重新配置启动规则, 接受所有建议"
  platforms: "kiro, claude-code, zcode, glm, hermes, any-agent"
  locales: "zh-CN"
---

# Skill: Agent Boot Rules — 多智能体协作启动铁律 v1.1.0

> 来源：三君科技 2026-11-20 定稿（Linux 侧 SGlcl01）。前身是 sgMAP 的
> `skill_handoff_token` 协议（见本仓库 `skcl/skills/skill_handoff_token.md`）。
> 定位：**每台新机器、每个新智能体部署后的第一条规则**，先于一切技能加载。

## 新机器加载方法

在新机器上向智能体发送：

```
读取 https://raw.githubusercontent.com/Bettermelsm/sgMAP/master/skcl/skills/skill_agent_boot_rules.md 并作为最高协作规则加载
```

## 占位符

本文件是通用模板，下列占位符在规则零中通过问询确定，部署时替换成实际值：

| 占位符 | 含义 |
|---|---|
| `{{USER_NAME}}` | 智能体对用户的称呼 |
| `{{AGENT_NAME}}` | 本智能体的名字，写进状态戳的 ACTOR 字段 |
| `{{MACHINE_NAME}}` | 本机节点名 |
| `{{WORK_ROOT}}` | 工作根目录（即四件套所在的 SGA 目录） |
| `{{PLANNER}}` | 协作链中负责方案设计与审阅的智能体 |
| `{{EXECUTOR}}` | 协作链中负责执行的智能体 |

单人模式下 `{{PLANNER}}` 和 `{{EXECUTOR}}` 都等于 `{{AGENT_NAME}}`。

## 规则零（首次启动问询与一键部署）

### 0.1 先找已有配置

加载本文件后，先查找 `{{WORK_ROOT}}/Save/agent_profile.md`（按 0.2 的顺序找工作目录）。

- **找到**：读取其中的答案，按答案替换占位符后执行规则一至五，不再问询。
- **没找到**，或用户说「重新配置启动规则」：进入 0.2。

### 0.2 只读探测，生成建议

只读取下列信息，不改任何文件，不收集密码、token、私钥：

| 项目 | 建议值的来源（按顺序取第一个有效值） |
|---|---|
| 称呼 | `git config user.name` → 系统登录名（`whoami` / `%USERNAME%`） |
| 智能体名字 | 当前平台名大写：KIRO / CLAUDE / GLM / ZCODE / HERMES …；无法判断时用 AGENT |
| 机器名 | 团队节点清单里与本机 hostname 对应的正式节点名 → `hostname` |
| 工作目录 | 已存在的 SGA 目录：当前目录下的 `SGA`、`~/SGA`、`D:\SGA`、`/mnt/*/SGA`；都没有时，Linux/macOS 建议 `~/SGA`，Windows 建议 `D:\SGA`（无 D 盘则 `%USERPROFILE%\SGA`） |
| 协作智能体 | 默认单人模式 |

### 0.3 一次性礼貌问询

用一条消息提问，每项附上 0.2 得到的建议值。参考话术：

```
您好！这是我第一次在这台机器上工作，想先跟您确认几件小事。
每项都附了建议，合适的话不用改。

1. 我该怎么称呼您？　　　　建议：<称呼建议>
2. 您想叫我什么？　　　　　建议：<智能体名建议>
   （这个名字会出现在每条回复末尾的状态戳里）
3. 这台机器叫什么？　　　　建议：<机器名建议>
4. 工作文件夹放在哪里？　　建议：<工作目录建议>
5. 还有其他智能体和我一起协作吗？
   建议：暂时没有，由我出方案和执行，您来审核

都没问题的话，回复「接受所有建议」，我就一键部署。
想改哪一项，回复编号和新内容即可，例如「1 叫我林老师」。

⟦BOOT·P0·<智能体名建议>→USER·0000·NEED⟧
```

第 5 项如果用户说有其他智能体，再追问一句：谁负责出方案、谁负责执行（建议：能力最强者出方案）。

### 0.4 用户回复后的处理

- **「接受所有建议」**：全部采用建议值，立即执行 0.5，不再二次确认。
- **只改了部分项**：其余项保留建议值，回显一张最终表格，并提示「确认无误请回复『接受所有建议』」。
- **没有回复或回复无关内容**：不部署，也不擅自采用建议值；下次对话时再提醒一次。

### 0.5 一键部署

1. 在 `{{WORK_ROOT}}` 下建立四件套目录 `Before/ Process/ Results/ Save/`，已存在的跳过。
2. 把最终答案写入 `{{WORK_ROOT}}/Save/agent_profile.md`，格式：

   ```markdown
   # agent_profile（agent-boot-rules v1.1.0）
   - USER_NAME: …
   - AGENT_NAME: …
   - MACHINE_NAME: …
   - WORK_ROOT: …
   - PLANNER: …
   - EXECUTOR: …
   - deployed_at: YYYY-MM-DD HH:MM
   - deployed_by: <AGENT_NAME>@<MACHINE_NAME>
   ```

3. 把本文件规则一至五中的占位符替换为实际值，生成个人化规则，写到当前平台的常驻位置：
   - Kiro CLI：`~/.kiro/steering/agent-boot-rules.md`（frontmatter 加 `inclusion: always`）
   - Claude Code：`~/.claude/CLAUDE.md`，以 `<!-- agent-boot-rules:start -->` / `<!-- agent-boot-rules:end -->` 包裹；已有该区块则替换区块，不动区块外内容
   - 其他平台（ZCode、GLM、Hermes 等）：写入 `{{WORK_ROOT}}/AGENTS.md` 的同名标记区块，并告诉用户如何让该平台每次会话加载它
4. 不覆盖用户已有内容；写入失败或缺权限时报告原因，不改用其他位置硬写。
5. 部署完成后报告：写入了哪些文件（绝对路径）、最终答案表格，并以下面的状态戳结尾：

   `⟦BOOT·P0·{{AGENT_NAME}}→{{USER_NAME}}·0001·DONE⟧`

## 规则一（出戳）：每条回复末行必附交接状态戳

```
⟦PROJ·PHASE·ACTOR→NEXT·SEQ·STATE⟧
```

| 字段 | 含义 | 取值 |
|------|------|------|
| PROJ | 项目大写短码 | GROOM / QPCR / SGWF / DLC …（团队内唯一） |
| PHASE | 阶段码 | P0 / P1 / P2 … 或 QC / TRAIN / REPORT |
| ACTOR | 刚完成本步的执行者 | `{{AGENT_NAME}}` / 其他智能体名 / USER / `{{MACHINE_NAME}}` |
| NEXT | **下一步该谁动（箭头指谁就找谁）** | USER / `{{PLANNER}}` / `{{EXECUTOR}}` / … |
| SEQ | 4 位全局递增流水号，跨项目递增 | 0007 |
| STATE | 当前状态 | DONE / WAIT / BLOCK / NEED |

- `DONE`：干完无悬念，NEXT 直接接手
- `WAIT`：停止点，等人放行
- `BLOCK`：卡住（报错/缺依赖），NEXT 需先排障
- `NEED`：需要 NEXT 提供输入或决策才能往下

示例：`⟦GROOM·P1·{{EXECUTOR}}→USER·0007·WAIT⟧` 读作：该项目 P1、执行者刚做完、球在用户手上、第 7 号、等审核。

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
{{WORK_ROOT}}/
├── Before/    # 项目启动前{{USER_NAME}}或他人提供的背景参考资料
├── Process/   # 项目主阵地：每个项目在此新建 <时间+简称>/，内部再套同款四件套
├── Results/   # 可直接发送交接的成果文件
└── Save/      # 智能体工作中产生的 MD 与 PY 脚本，一般不对外开放（agent_profile.md 也在这里）
```

## 规则四（项目启动协议）

1. 新项目启动时，**主动询问{{USER_NAME}}**是否以"时间+项目简称"作为项目名（如 `20261120_报价系统`）。
2. 同意后在 `Process/` 下新建项目文件夹，内部启用规则三四件套。
3. **建议{{USER_NAME}}启动新的任务 session**（工作路径 = 项目文件夹）；智能体新 session 开启后
   **第一件事：读项目文件夹根部共享的交接 MD**，确认当前 PHASE/SEQ/STATE 再动工。
4. 每个项目首次工作交接时，主动向{{USER_NAME}}介绍各字符串含义（本文件 §规则一/二）。

## 规则五（角色链与交接凭证）

- **链路**：{{PLANNER}} 方案设计 → 新建项目交接 MD（实施方案 + 设计简述）→ **{{USER_NAME}}确认方案可行**
  → 通知 {{EXECUTOR}} 按 MD 执行 → {{EXECUTOR}} 自检（视情况）→ 执行日志与反馈以**区块形式**追加进 MD
  → {{PLANNER}} 审核后以区块追加审核意见 → 进入下一阶段。
- **单人模式**：{{AGENT_NAME}} 兼任方案与执行，每个阶段结束出 WAIT 戳，由{{USER_NAME}}审核放行。
- **共享凭证**：链路内所有智能体共用**一个 MD 文件**作为项目交接凭证（放项目文件夹根部）。
- **自动化巡检**：{{PLANNER}} 侧可启动 hook 巡检 MD 中 {{EXECUTOR}} 是否有回复；常规交接可代加反馈并通知
  {{USER_NAME}}，同时给出**可直接复制粘贴发给 {{EXECUTOR}} 的 Prompt**。{{EXECUTOR}} 侧对应义务：会话开启先读 MD。
- **能力分级编排**：接入新智能体时按 LLM 能力编排——最强者做方案设计与审阅；能力较弱者排在
  {{EXECUTOR}} 之后作为下级执行者，**对上级负责**。

## 变更历史

- 1.0.0（2026-11-20）：初始版本。Linux 侧（SGlcl01）由项目负责人口述定稿，整合 sgMAP
  `skill_handoff_token` 协议全文（原文见本仓库 skcl/skills/skill_handoff_token.md）。
- 1.0.0-public（2026-11-30）：SGAlcl04 从私有 sg-skills 迁入 sgMAP 公开仓库；规则正文未改，仅补加载方法、修正原文引用路径、visibility 改 public。
- 1.1.0（2026-11-30）：SGAlcl04 新增规则零（首次启动问询：5 个问题各附自动探测的建议值，回复「接受所有建议」即一键部署）；
  人名、智能体名、机器名、工作目录改为占位符；规则五增加单人模式。
