---
name: summoners-war
description: 魔灵召唤 (Summoners War: Sky Arena) 攻略助手。核心能力：RTA Ban/Pick 博弈分析、阵容推荐、魔灵克制关系。使用场景：(1) RTA 实时对战 ban/pick 决策，(2) 魔灵符文搭配推荐，(3) 地下城/试炼之塔阵容推荐，(4) 当前版本强度查询。关键词：魔灵召唤、Summoners War、RTA、ban、pick、符文、阵容、counter、克制、swranking。
metadata:
  emoji: ⚔️
---

# Summoners War 攻略 Skill

## 数据来源

默认数据站：**swranking.com**（用户持有会员）。所有数据抓取优先使用 swranking。

其他可用来源：
- swarfarm.com — 魔灵基础数据（属性、技能系数）
- 贴吧/B站 — 版本更新解读、实战视频

---

## 工作流程

### 流程 1：RTA Ban/Pick 决策

这是本 skill 的核心场景。当用户在 RTA 对战中需要 ban/pick 建议时：

**Step 1 — 获取战场信息**

向用户收集：
- 对方已选的魔灵（按顺序）
- 我方已选的魔灵（按顺序）
- 当前轮次（选人第几手/ban阶段）
- 对方可能的核心魔灵（如果有情报）
- 段位（影响 meta 差异）

**Step 2 — 分析对手策略**

根据对方已选魔灵，推断其意图：
- 控制流？（水前锋、风画师、火奥等）
- 一波流？（风龙、水海盗、火极地等）
- 续航流？（水方舟、风熊猫、光帕等）
- 单点秒杀？（火杀手、水伊夫里特等）

**Step 3 — 查询克制关系**

使用 `web_fetch` 抓取 swranking 的克制数据，或查阅 `references/counters.md`：
- 按元素克制：水→火→风→水，光暗互克
- 按角色克制：免疫 vs 破甲、清除 vs 控制、禁疗 vs 回复

**Step 4 — 博弈分析**

调用 **game-theorist** skill 进行博弈建模：
- 预测对方 ban 的目标
- 计算我方 ban 的收益矩阵
- 给出最优 ban/pick 建议及替代方案

**Step 5 — 输出建议**

```
🎯 建议 Ban: [魔灵名]
   理由: 威胁我方核心 [X]，ban 掉后对方阵容失去 [Y]

📋 建议 Pick: [魔灵名]
   理由: 克制对方 [A]，与我方 [B] 联动

🔄 替代方案: [魔灵名]
   如果对方 ban 了你的首选，考虑 [替代]
```

### 流程 2：符文搭配查询

用户询问魔灵符文时：

1. 先用 `web_fetch` 抓 swranking 该魔灵页面的推荐符文
2. 解读 2/4/6 号位主属性选择
3. 解释套装搭配逻辑
4. 结合用户段位给出平民/高端替代

### 流程 3：阵容推荐

用户询问某关卡/玩法阵容时：

1. 确认目标（速刷/开荒/PVP）
2. 抓取 swranking 通关记录/热门阵容
3. 检查用户是否拥有关键魔灵
4. 给出梯队推荐（T0→T1→替补）

### 流程 4：版本强度查询

1. `web_fetch` swranking 首页/Tier List
2. 提取当前版本 S/A/B 级魔灵
3. 标注变化（升/降级原因）
4. 存入知识库 `knowledge/summoners-war/`

---

## 元素克制速查

```
水 💧 → 火 🔥 → 风 🌪 → 水 💧
光 ✨ ↔ 暗 🌑

优势：+15% 暴击率，伤害+20%
劣势：-15% 暴击率，未命中概率+50%
```

## RTA 常见套路识别

| 套路 | 核心魔灵 | 应对思路 |
|------|---------|---------|
| 速控 | 水前锋/风画师/火奥 | 免疫手(火方舟)、意志符文、高速清除 |
| 一波 | 风龙/水海盗/双AOE | 意志套、水人鱼、火吸血鬼 |
| 单秒 | 火杀手/水伊/风丑 | 保护符文、复活、高血量 |
| 续航 | 水方舟/风熊猫/光帕 | 禁疗、破甲集火、控制 |
| 炸弹 | 水炸弹/火炸弹 | 清除免疫、高速先手 |

---

## 参考资源

- `references/meta.md` — **当前版本 RTA Meta 完整分析（Season 37）**，含 Tier List、水花兄弟/垃圾兄弟/三巨头配对、Ban建议
- `references/highdata_all.json` — 150个魔灵的完整配对数据（highOneWithOneList/三巨头/克制关系）
- `references/rta_all.json` — 150个魔灵的基础统计（出场率/胜率/Ban率）
- `references/compiled_pairings.json` — Top50魔灵编译配对数据
- `references/id_map.json` — 魔灵ID→中文名映射表
- **game-theorist** skill — 博弈建模引擎

### 数据刷新

当需要更新 Meta 数据时：
1. 确保 swranking 登录态有效（Cookie + Authentication Header）
2. 抓取统计: `GET /api/monster/statistical?monsterId=&season={N}&version={V}&level=1&real=0&factor=0.01&pageNum=1&pageSize=15&sortField=pickRate&sortOrder=desc`
3. 抓取配对: `GET /api/monster/highdata?monsterId={ID}&season={N}&version={V}&level=1&factor=0.01&real=0&pageSize=30`
4. 认证所需：Cookie `JSESSIONID=xxx` + Header `Authentication: xxx`
