# ip-company-strategy-cockpit

**把一家互联网 IP 企业的全要素信息 → 炼成一块「替一把手做决策」的高密度战略仪表盘。** 一个 Claude / Codex Agent Skill。

> 七步管线「框 · 采 · 分 · 炼 · 断 · 现 · 养」—— 全要素收集 → 分门别类 → 层层萃取 → 收敛成一句论断 → 收纳成高密度盘 → 治理成活器官。

## 核心判断

**不发明新方法，而是把生态里已有的积木(skills)串成一条 IP 企业专用管线。** 本 skill 只负责**编排顺序 · 接缝规格 · 质量门**;每一步都委派一个成熟 skill，不复制其内容。

适用于 **IP 驱动的互联网企业**:创始人 IP / MCN / 内容电商 / KOL 矩阵 / 直播电商。

## 第一性原理(三条)

1. **论断 ≠ 描述;净 ≠ 毛** —— IP 企业看板第一性 = 看穿口径虚高(毛 GMV → 净收入)。
2. **MECE > 全面;Action Title > Topic Title** —— 每步收敛而非堆叠。
3. **仪表盘是论证装置，不是数据归档** —— 每格必含 Governing Thought × 证据 × So-What × Action。

## 七步管线

| 步 | 名 | 干什么 | 委派积木 |
|---|---|---|---|
| 0 框 Frame | 定替谁做哪个决策 + 停止条件 | `research-design-gate` / `yuanli-research-max` |
| 1 采 Collect | 全要素收集(外部 7 渠道 + 内部数据底座) | `agent-reach` · `interface-reverse-engineer` · `db-reverse-engineer` |
| 2 分 Classify | 分门别类成 IP 企业八元素(MECE) | `db-reverse-engineer` |
| 3 炼 Distill | 层层萃取 L1→L5 + 横纵双轴 | `info-5l` · `hv-deep-research` |
| 4 断 Converge | 收敛成战略论断金字塔 | `high-density-mckinsey-report-designer` · `osa-strategy-card-distiller` |
| 5 现 Render | 收纳成高密度战略仪表盘 | `high-info-density-dashboard-designer` · `taste-skill` |
| 6 养 Govern | 治理与代谢 | `yuanli-os-company-brain` |

## IP 企业「四看穿」通用透镜

可套**任意** IP 企业:① 看穿毛 GMV(退款黑洞) ② 看穿集中度(单点失效) ③ 看穿矩阵(僵尸账号/目标失真) ④ 看穿第二曲线(净效率最高却最小的引擎)。

## 仓库内容

| 文件 | 说明 |
|---|---|
| [`SKILL.md`](SKILL.md) | 可复用 skill — 七步编排 + 七门质量闸 + 八元素分类法 + 边界 |
| [`references/METHODOLOGY.md`](references/METHODOLOGY.md) | 深度方法论手册 — 逐步 io/积木/门/N=1 + 五层萃取落地 + 12 维验收表 + 治理三圈 + 复用 checklist |
| [`references/blueprint.html`](references/blueprint.html) | 老钱风(象牙宣纸·私人银行)单文件蓝图一页纸 — 七步流程图 + 阶段卡 + 积木地图 + 12 维密度雷达(纯 SVG,零依赖) |

## 安装

```bash
# 作为 Claude Code skill
git clone https://github.com/moonstachain/ip-company-strategy-cockpit.git \
  ~/.claude/skills/ip-company-strategy-cockpit
```

或把整个目录放进 `~/.claude/skills/`。触发词:「把 X 公司做成战略仪表盘」「IP 企业战略看板」「全要素 → 战略洞察」「看穿毛 GMV」。

## N 状态(诚实标注)

**N=1 实验性** —— 唯一贯穿实证是一家直播电商 IP 企业(2026-06,数据已脱敏)。N=2 候选(另一家 IP 企业)跑通后升 stable，并据偏差修订接缝规格。

## 关联积木

`research-design-gate` · `yuanli-research-max` · `agent-reach` · `interface-reverse-engineer` · `db-reverse-engineer` · `info-5l` · `hv-deep-research` · `high-density-mckinsey-report-designer` · `osa-strategy-card-distiller` · `high-info-density-dashboard-designer` · `taste-skill` · `yuanli-os-company-brain`

## License

MIT © 2026 moonstachain
