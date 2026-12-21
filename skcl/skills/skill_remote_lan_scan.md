---
name: remote-lan-scan
description: >-
  从与扫描仪同网段的 Linux 机器，用 SANE/eSCL（sane-airscan）无驱动扫描局域网网络扫描仪
  （打印一体机或独立扫描仪）：设备发现与可靠设备名写法、进稿器（ADF）多页连续扫描、
  平板（Flatbed）单页扫描、多页合并 PDF，以及实测踩过的坑清单（默认灰度、设备名索引失效、
  进稿器页面歪斜、跨网段 mDNS 限制、任务中断后的恢复）。
  当用户说「扫描」「扫描成 PDF」「放到进稿器」「扫描仪」「scanimage」「eSCL」「airscan」
  或需要把纸质文件数字化归档时使用。
license: MIT
compatibility: Linux + sane-airscan（含 img2pdf）；扫描仪需支持 eSCL（即 AirPrint/无驱动扫描），且与执行机同网段
metadata:
  version: "1.0.0"
  status: "DRAFT"
  owner: "sea"
  created: "2026-12-21"
  last_updated: "2026-12-21"
  last_review: "2026-12-21"
  risk_level: "low"
  visibility: "public"
  triggers: "扫描, 扫描成PDF, 进稿器, 扫描仪, 网络扫描, scanimage, eSCL, airscan, ADF, 纸质文件数字化"
  platforms: "linux, any-agent"
  locales: "zh-CN"
---

# Skill: Remote LAN Scan — 局域网 eSCL 网络扫描 v1.0.0

> 来源：2026-11～12 在一台 eSCL 网络一体机上的实战沉淀，已通用化——
> 所有 IP、MAC、机器名、本地路径一律占位符，不含任何内网信息。
> 远程打印（CUPS 队列维护、彩色/双面）是另一套私有技能，本技能独立可用。

## 用途

从同网段的 Linux 机器无驱动扫描局域网扫描仪：进稿器多页 / 平板单页，合并为 PDF 归档。

## 前置

```bash
sudo apt install sane-airscan img2pdf   # Debian/Ubuntu
```

占位符约定：
- `{{SCANNER_IP}}` — 扫描仪 IP；eSCL 服务通常在端口 80，路径 `/eSCL`
- `{{SCANNER_NAME}}` — 设备发现列表里的名称（如厂商+型号）

## 1. 发现与设备名（先读这里的坑）

```bash
airscan-discover   # 输出 escl:http://{{SCANNER_IP}}:80 条目
scanimage -L       # 列出 airscan:e0:{{SCANNER_NAME}}、escl:…、airscan:w0:…（WSD）等
```

**设备名索引会失效，正式扫描用显式三段式全名**（格式见 `sane-airscan(5)`，`协议:名称:URL`）：

```
airscan:escl:{{SCANNER_NAME}}:http://{{SCANNER_IP}}/eSCL
```

- `airscan:e0` 里的 e0 只是发现列表的序号：任务失败后设备可能掉出发现列表，e0 随即报
  `Invalid argument`（WSD 项报 `Error during device I/O`）。显式全名跳过发现，最可靠。
- `airscan:` 前缀不能省——省略后 scanimage 会路由到另一个同名 "escl" 后端而失败。

## 2. 扫描前状态检查

```bash
curl -s http://{{SCANNER_IP}}/eSCL/ScannerStatus
# State 应为 Idle；AdfState：ScannerAdfLoaded=纸在进稿器，ScannerAdfEmpty=进稿器空（纸可能在平板）
```

- **进稿器有纸时不要发起平板任务**：设备报 I/O error（`POST /eSCL/ScanJobs` 甚至返回 500），
  扫描服务可能卡在错误态，之后连进稿器任务都失败；纸张位置与任务类型匹配后即恢复。
- 对方说"放好了"没说哪里时，用 `AdfState` 判断：Loaded=进稿器，Empty=平板。

## 3. 进稿器（ADF）多页扫描

```bash
mkdir -p /tmp/scan
timeout 570 scanimage -d 'airscan:escl:{{SCANNER_NAME}}:http://{{SCANNER_IP}}/eSCL' \
    --source ADF --mode Color --resolution 300 --format jpeg \
    --batch=/tmp/scan/page-%03d.jpg
img2pdf /tmp/scan/page-*.jpg -o /tmp/scanned.pdf
```

- ⚠️ eSCL 默认 `--mode Gray`（黑白）——**彩色必须显式 `--mode Color`**。
- 多页彩色用 `--format jpeg`：彩色 PNG 体积爆炸，JPEG 可直接喂 img2pdf。
- `--batch=` 必须带等号（`-b FILE` 报 argument without option）；`--batch` 不能与 `-n` 同用。
- 不要加 `-p`（进度）——会刷出几千行无换行的 `Progress:`。
- 空纸结束是**正常完成**：`Document feeder out of documents … Batch terminated, N pages scanned`（约 15–20 s/页）。
- 干跑校验（验证参数、设备可开）：同样命令去掉 `--batch`、加 `-n`。
- 中断或重放纸之后设备可能几秒内拒开（`Invalid argument`）：轮询 ScannerStatus 到 Idle、干跑通过再开扫。
- 长任务不要丢进"可被随手取消"的后台执行：中途取消会让设备丢弃正在扫的页、
  **把进稿器里所有页全部吐出**，每张纸都得重新放。

## 4. 平板（Flatbed）单页

```bash
scanimage -d 'airscan:escl:{{SCANNER_NAME}}:http://{{SCANNER_IP}}/eSCL' \
    --source Flatbed --mode Color --resolution 300 > /tmp/scan/page.png
```

- 平板一次一页；多页走 ADF。
- 平板**不要用 `--batch`**（会等回车）；用 stdout 重定向。
- 平板无歪斜；全幅尺寸与进稿器一致。

## 5. 实测坑清单

| 现象 | 处理 |
|---|---|
| 扫出来是黑白 | eSCL 默认 Gray，显式 `--mode Color` |
| 各页字节数相同就当内容相同 | 错——同尺寸同压缩参数下很常见；用 `md5sum` 判重 |
| 彩色存疑 | `python3 -c "from PIL import Image; print(Image.open(f).mode)"` 应为 RGB |
| ADF 页面歪斜 1–2.4°、平移 1–3 mm，每页不同 | 裁切区域设成正好 A4（210×297）会切掉页边一条；要保完整用全幅（如 215.985×355.6 mm），页脚下方会留白 |
| 页脚附近黑色阴影线、纸边内 1–2.4 mm 灰底 | 正常现象，需要时后处理修 |
| 跨网段发现不了设备 | eSCL 发现走 mDNS/组播不跨网段——**扫描必须在同网段机器上执行** |

## 6. 后处理（可选；未要求对齐时保持原样交付）

- 歪斜校正：对页脚/页眉文本带做行投影方差最大化求角度，PIL 旋转。
- 页脚下方空白区刷白（除细阴影线外还有内容就拒绝）；只刷两侧 6 mm 内的浅中性灰像素，避免伤红章红字。
- 合成 PDF：PIL 300 dpi、JPEG q92、4:4:4、`save_all=True`（7 页实测约 4.3 MB）。

## 变更历史

- 1.0.0（2026-12-21）：实战沉淀通用化发布；来源设备 Canon MF650C Series，IP/MAC/路径已脱敏。SGAlcl04。
