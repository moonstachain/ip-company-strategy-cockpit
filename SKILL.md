---
name: ip-company-strategy-cockpit
description: 把一家互联网 IP 驱动型企业(创始人IP/MCN/内容电商/KOL矩阵)的关键信息,用一条七步管线「框·采·分·炼·断·现·养」全要素收集→分门别类→层层萃取→收纳成一块"替一把手做决策"的高密度战略仪表盘。本 skill 只编排顺序+接缝规格+质量门,每步委派一个已有 skill,不复制其内容。触发词:"把 X 公司做成战略仪表盘"、"IP 企业战略看板"、"全要素→战略洞察"、"这家 IP 公司怎么样做个战略盘"、"创始人IP/MCN/直播电商战略分析驾驶舱"、"把活体看板重写成战略洞察"、"看穿毛 GMV"。NOT for:单只股票分析、公众号写作、纯名词解释、单纯做 UI(用 interface-reverse-engineer)、纯写报告不出盘(用 high-density-mckinsey-report-designer)。
title: 「IP 企业 → 战略仪表盘」炼成法 — 七步管线把全要素收纳成替一把手决策的高密度盘
version: 0.1.0
trigger: /ip-cockpit
aliases: [ip-cockpit, ip企业战略仪表盘, 战略仪表盘炼成法, ip-company-cockpit, 框采分炼断现养]
repo: https://github.com/moonstachain/ip-company-strategy-cockpit
license: MIT
---

# 「IP 企业 → 战略仪表盘」炼成法 (ip-company-strategy-cockpit)

> **N=1 实验性**(唯一贯穿实证:某直播电商 IP 企业 · 直播电商 · 2026-06)。N=2 候选(另一家 IP 企业)跑通后升 stable。
>
> **核心判断**:本 skill **不发明新方法**,而是把生态里已有的积木串成一条 IP 企业专用管线。
> 每步委派一个成熟 skill,本 skill 只负责 **编排顺序 · 接缝规格 · 质量门**。完整方法论见
> 本仓 [`references/METHODOLOGY.md`](references/METHODOLOGY.md) + 老钱风蓝图 [`references/blueprint.html`](references/blueprint.html)。

## 何时用

用户给一家 **IP 驱动的互联网企业**(创始人 IP / MCN / 内容电商 / KOL 矩阵 / 直播电商)的任意入口
(一个 URL / 一个账号 / 一份数据 / 一块活体看板),想要的不是"了解一下",而是一块
**替一把手做决策的高密度战略仪表盘** —— 就走这里。

典型说法:"把 X 公司做成战略仪表盘"、"这家 IP 公司增长到底坏在哪"、"把这个运营看板重写成战略洞察"、
"全要素摸清楚 + 出个战略盘"、"看穿它的毛 GMV"。

## 不要用于(边界)

- ❌ 单只股票/基金分析(用 `quant-fund-factor-product-research` / `serenity-*`)
- ❌ 公众号长文写作(用 `wechat-writer`)、纯名词解释(直接答)
- ❌ 只逆向一张 UI 截图(用 `interface-reverse-engineer`)、只写文档报告不出盘(用 `high-density-mckinsey-report-designer`)
- ❌ 持续盯多品类爆款打分排榜(用 `viral-benchmark-radar`)

## 第一性原理(三条 · 每步回头校验)

1. **论断 ≠ 描述;净 ≠ 毛** —— IP 企业看板第一性 = 看穿口径虚高(毛 GMV → 净收入)。
2. **MECE > 全面;Action Title > Topic Title** —— 每步收敛而非堆叠。
3. **仪表盘是论证装置,不是数据归档** —— 每格必含 Governing Thought × 证据 × So-What × Action。

## 七步管线「框 · 采 · 分 · 炼 · 断 · 现 · 养」

每步 = 输入 → **委派积木** → 输出 → **质量门**。委派时调用对应 skill,不复制其内容。

| 步 | 名 | 委派积木(Skill 工具调用) | 输出 | 质量门 |
|---|---|---|---|---|
| **0 框** Frame | 定替谁做哪个决策 | `research-design-gate` 或 `yuanli-research-max` P0 | 1 个可证伪决策问题 + 受众(一把手) + 停止条件 | 决策问题能否一句话答"是/否/往哪走"?只是"了解一下"→ 退回 |
| **1 采** Collect | 全要素收集 | `agent-reach`(7 渠道);活体 UI → `interface-reverse-engineer`;大库 → `db-reverse-engineer` Step1 | 原始素材池 + 数据基座(每数字标口径/源/时点) | 每个数字能否答"什么口径/哪来的/哪个时点"?口径未知 → 不入盘 |
| **2 分** Classify | 八元素 MECE 分类 | `db-reverse-engineer` Step2 七维 + 本 skill「IP 企业八元素」 | 元素清单 + 标签(来源/口径/可信度/敏感级) | 八元素 MECE?有无无处归类 / 重复归类? |
| **3 炼** Distill | 层层萃取 + 双轴 | `info-5l`(L1→L5) + `hv-deep-research`(纵=历时/横=共时) | 洞察候选(L4 级) + 可复现框架 | 萃取到 **L4** 了吗?(L2 只是特征)双轴交叉了吗? |
| **4 断** Converge | 收敛成金字塔 | `high-density-mckinsey-report-designer`(GT/SCQA/MECE/Action Title) + `osa-strategy-card-distiller` 七门 | 母论断 + 4 支柱 + 3 个 10× + RACI + 5 不该做 | **三质检**:① 唯一 ② 可证伪 ③ 行动 |
| **5 现** Render | 高密度仪表盘 | `high-info-density-dashboard-designer`(12维+6模块) + `taste-skill` 工艺 | 自包含仪表盘(战略层+运营钻取双层) | 12 维 ≥4 分 + 8 反模式零命中 + 每 tab 4 件套 |
| **6 养** Govern | 治理与代谢 | `yuanli-os-company-brain` 三圈;敏感隔离原则 = wiki 概念 `industrial-ip-equity-architecture` | 元信息层 + 演化轨迹 + 刷数据即重算 | 派生层"现算"非"硬编码";敏感数据硬隔离;附录 D 假设跟踪在 |

> **接缝规格(本 skill 的真正价值)**:L1-L3 是"采+分"产物(描述层);**L4 是"炼"产物,L5 是"断"产物**(论断层)。
> 多数失败看板停在 L2(漂亮特征展示)就交付——这正是第一性原理 ① 要狙击的。

## IP 企业「全要素八元素」分类法(第 2 步用)

质量(收入/退款/净/毛利) · 流量(曝光/转化/千次GMV) · IP矩阵(账号/人设/平台) · 组织(部门/人效/RACI)
· 资本(股权/控制权/融资,**敏感**) · 时间(月度/环比/cohort) · 目标(年度目标/达标率) · 治理(口径/三圈/隔离)。
每元素标:来源 · 口径 · 可信度 · 敏感级。

## IP 企业「四看穿」通用透镜(第 3-4 步用 · 可套任意 IP 企业)

① **看穿毛 GMV**(退款黑洞) ② **看穿集中度**(部门/平台/IP 单点失效) ③ **看穿矩阵**(僵尸账号/目标失真)
④ **看穿第二曲线**(净效率最高却最小的引擎)。某直播电商 IP 企业 4 支柱即其 N=1 实例。

## 仪表盘标准骨架(第 5 步产出)

```
P0 Hero — Governing Thought 大字 + 数据基座徽章 + 全局【毛 ⇄ 净】切换开关(签名交互)
一层 战略洞察:战略论断 · 退款黑洞 · 集中度风险 · 账号矩阵 · 隐藏引擎 · 行动路径
二层 运营钻取:实时 · 账号成长 · 转化分析 · 部门进度 · 年度总览(原运营颗粒度 = 战略层的下钻证据)
```
每个战略 tab 强制 4 件套:**Action Title + N 证据(图/数) + So-What + 1 个决策派发**。
视觉默认沿用象牙宣纸·私人银行(老钱风):纸底 `#F4EFE3` / 豆沙红 `#6E2A30` / 深绿 `#243B30` / 古金 `#A98C53` / 全衬线 / 零发光 / 零 emoji。

## 七门质量闸(交付前逐项过)

1. **框门**:决策问题可证伪、受众是一把手、有停止条件
2. **采门**:每个数字有口径/源/时点;数据基座 verbatim 不改数字
3. **分门**:八元素 MECE,敏感级标清
4. **炼门**:炼到 L4(非 L2),横纵双轴交叉过
5. **断门**:Governing Thought 过三质检(唯一/可证伪/行动)
6. **现门**:12 维 ≥4 + 8 反模式零命中 + 每 tab 4 件套
7. **养门**:派生层现算(不硬编码) + 敏感数据三圈隔离 + 附录 D 假设标 ±X%

## 边界

- ❌ **不替用户做行业判断** —— 只把数据已指明的洞察密度做到咨询级。
- ❌ **不重写/复制已有 skill 内容** —— 七步各委派对应 skill,本 skill 只编排 + 引用。
- ✅ 适用:**IP 驱动的互联网企业**(创始人 IP / MCN / 内容电商 / KOL 矩阵)。
- ✅ **敏感数据(财务/股权)治理隔离** —— 第 6 步 institutional 圈硬隔离;原则见 wiki 概念 `industrial-ip-equity-architecture`。
- ⚠️ **N=1 实验性**(仅某直播电商 IP 企业)。N=2 候选另一家 IP 企业再升级,据偏差修订接缝规格。

## N=1 案例:某直播电商 IP 企业(直播电商)

决策问题"增长坏在哪/再造爆款 vs 修结构" → 读活体运营看板抽内嵌 JSON(133日+36月+退款+目标)
→ 六类拆解 → info-5l 炼到 L4("毛 GMV 是虚账")→ Governing Thought("毛 GMV 虚账…53% 退款 / 57% 单账号 / 85% 单平台…修三件结构")
→ 11 视图双层 + 毛/净 toggle + 老钱风 → 派生层现算 + 附录 D 假设跟踪。
成品:某直播电商 IP 企业战略驾驶舱·本地成品(111KB 自包含单文件)。

## 关联积木(全部已存在,绝对路径见 METHODOLOGY.md 第 8 节)

`research-design-gate` · `yuanli-research-max` · `agent-reach` · `interface-reverse-engineer` · `db-reverse-engineer`
· `info-5l` · `hv-deep-research` · `high-density-mckinsey-report-designer` · `osa-strategy-card-distiller`
· `high-info-density-dashboard-designer` · `taste-skill` · `yuanli-os-company-brain`
· (wiki 概念) `industrial-ip-equity-architecture`
