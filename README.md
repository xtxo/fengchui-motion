# 风吹影画 · FengChui Motion (`fengchui-motion`)

**风吹AI 宣纸国风影视作品集 + 可复刻 AI 短片 Agent Skill 开源仓库。**

- 🌐 **在线展厅（GitHub Pages）**：https://xtxo.github.io/fengchui-motion/
- 🎬 **首页原则**：只展示最终成片作品；点击任意作品进入 **专属详情页（`#work/<id>`）**，完整查看制作过程、先图后片 2K 定桩原画、合片前分段单镜与标准 **`SKILL.md`**。

---

## 已收录成片与对应 Skill

| 编号 | 成片作品 | 详情页直达 | 对应 Agent Skill |
| :--- | :--- | :--- | :--- |
| **01** | **金羊游九州 · 五城贺岁**（`00:26` · 1080p） | [查看详情与制作过程](https://xtxo.github.io/fengchui-motion/#work/golden-lamb-odyssey) | [`skills/cctv-festive-city-odyssey/SKILL.md`](skills/cctv-festive-city-odyssey/SKILL.md) |

---

## 以后新增新作品 / 新风格规范

1. 在 `skills/<style-slug>/SKILL.md` 沉淀该风格的完整工作流、提示词规范与避坑经验；
2. 将最终成片（网页秒开版 1080p）、封面、过程原画与单镜素材放入 `media/`；
3. 在 `data/catalog.json` 的 `works` 数组新增一条作品对象并 `git push`，首页自动新增成片卡片、点击即拥有独立详情页与 Skill 复制页。
