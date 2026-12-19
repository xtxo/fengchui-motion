# 风吹影画 · FengChui Motion

**风吹AI** 开源影视风格库与精品 AI 短片放映厅。  
这里不只存放成片，更把每一支跑通的视觉风格与实操经验，沉淀为一套 AI Agent 可直接复用的标准 **`SKILL.md`** 制作方法论。

- 🌐 **在线放映厅（GitHub Pages）**：https://xtxo.github.io/fengchui-motion/
- 📦 **风格 Skill 目录**：[`skills/`](skills/)

---

## 一、已收录风格与代表作

| 风格编号 | 风格名称 | 代表成片 | 对应 Agent Skill | 核心工作流 |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **央视国潮多城贺岁风** | 《金羊游九州 · 五城贺岁》（`00:26`） | [`skills/cctv-festive-city-odyssey/SKILL.md`](skills/cctv-festive-city-odyssey/SKILL.md) | 拆解借鉴 → Nano Banana 3 出 2K 定桩图审版 → 首段样片定调 → Flow 拟人慢速分批生片 → 逐帧排雷 → 1.3× 提速配乐精剪 → 实体包围盒鎏金包装 |

---

## 二、核心制作哲学（为什么能稳定出大片？）

1. **先出图审定，再开生视频**：先用 Nano Banana 3 生成多角度角色定妆母版与各场景 2K 首帧定桩图，审美和主角一致性一次锁死；
2. **首条样片定调，绝不盲跑**：先只跑第 1 段 8 秒样片验收灵动度与速度感，确认过关后再批量生成；
3. **拟人慢速防风控**：在 Google Flow 中严格模拟真人节奏——单次仅出 `x1`、每条出完下载后再随机冷却 **3.5～4.5 分钟**、单批最多 **5 条**、满 5 条停 **30 分钟以上**，绝不脚本一口气连发十几条；
4. **逐帧排雷 + 商业大片级后期**：逐帧审片裁掉穿帮与多余人声，统一 `1.25×～1.32×` 央视商业大片提速、光闪无缝转场、Lyria 纯器乐交响配乐，并用纯字形实体包围盒实现 0 像素误差鎏金国潮文字包装。

---

## 三、目录结构与后续上新规范

```text
fengchui-motion/
├─ index.html                                    # 纯静态宣纸国潮放映厅 + Skill 在线阅读器
├─ data/catalog.json                             # 数据驱动作品表（上新只需追加一条 JSON）
├─ media/
│  ├─ videos/                                    # 网页秒开版 MP4 成片与单镜
│  ├─ posters/                                   # 16:9 高清封面图
│  └─ refs/                                      # Nano Banana 3 2K 角色与分镜定桩原画
└─ skills/
   └─ cctv-festive-city-odyssey/
      └─ SKILL.md                                # 风格 01 完整 SOP 与避坑规范
```

### 以后每新增一个风格/成片只需 3 步：
1. 在 `skills/<style-slug>/SKILL.md` 写入该风格的制作流程、提示词模板与避坑清单；
2. 将压制好的网页流畅版视频（建议 1080p `CRF 21`，单文件 `< 20 MB`）放入 `media/videos/`、封面放入 `media/posters/`；
3. 在 `data/catalog.json` 的 `films` 与 `skills` 数组追加记录并 `git push`，GitHub Pages 1 分钟自动更新上线。

---

> 注：本站展示之视频画面与背景配乐均由 AI 辅助创作（Google Flow / Nano Banana 3 / Veo 3.1 / Lyria 3.5 + FFmpeg/Python 精剪包装）。
