---
title: "Krea 2 vs MOSS-Image 巨构场景横评：16:9 2MP 裸底模，谁能扛住倒悬双城与反重力物理考题"
date: 2026-12-05
categories: ["AI 工具"]
tags: ["ComfyUI", "模型评测", "提示词"]
description: "继人像横评之后，用一道包含倒悬双城、尖塔对尖留缝、超小热气球参照物与反重力倒流瀑布的 16:9 2.0MP 英文巨构长提示词，在无 LoRA 条件下实测 5 款 MOSS 与 9 款 Krea 2 模型，看看两套架构在硬核空间构图与物理逻辑上的真实差距。"
cover: /assets/img/posts/krea2-vs-moss-megastructure-eval/top4-showdown.webp
---

上一篇[人像横评](/posts/krea2-vs-moss-portrait-eval/)看的是东亚人像、皮肤质感与 LoRA 生态，但这还远不是本地文生图的全部——之前折腾 [comfyui-skills](/posts/comfyui-skills/) 时我专门整理过巨构场景的提示词写法，而巨构恰恰是最能把模型**空间构图能力、尺度参照物控制、反常识物理理解**一次性照出原形的考题。

这次不挂任何 LoRA，把分辨率拉齐到 **16:9 · 2.0 MP**，用完全相同的英文巨构长提示词和统一随机种子，实测了 **5 款 MOSS 模型（官方 + 4 款 T0）**和 **9 款 Krea 2 模型（官方 + 8 款 T0）**，一共 14 张 2MP 裸底模直出。

---

## 这道巨构考题难在哪里？

测试提示词来自倒悬双城构图，里面埋了 **6 条环环相扣的空间与物理硬约束**：

```text
Two terracotta cities face one another across a narrow horizontal band of open sky: an inverted city hangs from the top edge with its towers pointing down, while its upright counterpart rises from the ground below. Their tallest central spires align tip to tip on the vertical centerline and almost touch, leaving a slim, clearly visible gap; the surrounding roofs step back to open a wider breathing space on either side. A single tiny warm-colored hot-air balloon floats just right of the centerline, halfway between the tips, its envelope and basket readable but dwarfed by both cities. A thin translucent cloud band lies behind the gap without hiding the balloon or the tips. A few waterfalls and fragments rise upward from the inverted streets toward the upper edge, away from the gap. Repeated stone arcades and stepped terraces establish scale, with restrained weathered surfaces, clearer near silhouettes, hazy middle districts and distant towers fading into dusk blue. Low warm dusk sunlight enters from the left, lighting left-facing masonry and casting long shadows to the right across both cities. A distant 24mm wide-angle view, balanced upper and lower city masses, the gap centered vertically. Surreal fantasy matte painting with photographic material realism, terracotta and dusk blue, quiet dreamlike depth.
```

真正会筛掉大量模型的陷阱主要在三条：

1. **尖塔尖对尖对齐，且必须留出清晰细缝**（既不能歪掉，也不能粘连成一根柱子）；
2. **单一枚极小热气球浮在中轴线略偏右、两塔之间**（一旦画得偏大，巨构的史诗尺度感立刻破功）；
3. **最致命的反重力物理考题**：`waterfalls and fragments rise upward from the inverted streets toward the upper edge, away from the gap`——上方倒悬城市里的瀑布必须**逆着画面重力向上涌向顶边、远离中央缝隙**，而不是按日常物理习惯往下滴进天空缝隙里。

测试环境与两套工作流参数如下（全部关闭 LoRA，统一 Seed `2026120599`）：

| 维度 | MOSS-Image（MOSS v2 工作流） | Krea 2（Krea2 Turbo 工作流） |
| :--- | :--- | :--- |
| 分辨率（16:9 · 2.0MP） | **1936×1088**（`multiple=16`） | **1920×1080**（`multiple=24`） |
| 采样器与步数 | `er_sde + simple`，25 步，CFG `3.0`，SLG `single=22` | `euler + simple`，8 步，CFG `1.0`，ZeroOut |
| 2.0MP 单图耗时 | **53–73 秒** | **30–32 秒**（快约 1.8–2.3 倍） |

---

## 官模与最佳对决：四张核心成品同框

先看两套架构的「官方底模」与「实测最佳」直接同框：

![MOSS 与 Krea 2 巨构场景 2x2 官模与最佳对决](/assets/img/posts/krea2-vs-moss-megastructure-eval/top4-showdown.webp "MOSS 官方 / MOSS 最佳 PaxSinica V3 / Krea 2 官方 / Krea 2 最佳 Kroma V7（点击可看大图）")

如果想逐张看清 16:9 建筑砖石、尖塔缝隙和热气球细节，可以切换下面的选项卡查看 6 张精选单图：

<div class="tabs">
<div class="tab-item" data-label="MOSS 官方">

![MOSS 官方 sft_int8 倒悬陶土双城巨构](/assets/img/posts/krea2-vs-moss-megastructure-eval/moss-official.webp "MOSS 官方 sft_int8 · 59.8s · 1936×1088 · 锐度 3.25")

</div>
<div class="tab-item" data-label="MOSS 最佳（PaxSinica V3）">

![MOSS 最佳 PaxSinica V3 倒悬陶土双城巨构](/assets/img/posts/krea2-vs-moss-megastructure-eval/moss-paxsinica-v3.webp "MOSS 最佳 · 全场总冠 PaxSinica V3 · 53.9s · 锐度 4.32")

</div>
<div class="tab-item" data-label="MOSS 精准标杆（hina R4）">

![MOSS hina R4 倒悬陶土双城巨构](/assets/img/posts/krea2-vs-moss-megastructure-eval/moss-hina-r4.webp "MOSS 单主塔精准标杆 hina R4 · 73.2s · 锐度 3.67")

</div>
<div class="tab-item" data-label="Krea 2 官方">

![Krea 2 官方 krea2_turbo 倒悬陶土双城巨构](/assets/img/posts/krea2-vs-moss-megastructure-eval/krea2-official.webp "Krea 2 官方 krea2_turbo · 32.5s · 1920×1080 · 锐度 1.28")

</div>
<div class="tab-item" data-label="Krea 2 最佳（Kroma V7）">

![Krea 2 巨构最佳 Kroma V7 倒悬陶土双城巨构](/assets/img/posts/krea2-vs-moss-megastructure-eval/krea2-kroma-v7.webp "Krea 2 巨构总冠 Kroma V7 · 31.4s · 锐度 2.33")

</div>
<div class="tab-item" data-label="Krea 2 广角亚军（Serendipity V30）">

![Krea 2 广角纵深亚军 Serendipity V30 倒悬陶土双城巨构](/assets/img/posts/krea2-vs-moss-megastructure-eval/krea2-serendipity-v30.webp "Krea 2 广角亚军 Serendipity V30 · 30.5s · 锐度 2.04")

</div>
</div>

放大到 1:1 逐一检查之后，两套架构的优劣分布得非常清晰：

- **MOSS 官方直接是成品，Krea 2 官方胜在逻辑、输在材质**：`MOSS 官方 sft_int8` 的晚霞金蓝过渡、陶土城邦层次和反重力瀑布完成度极高，直出就能当壁纸；`Krea 2 官方 krea2_turbo` 其实把 6 条空间与物理指令**全部精准画对了**（包括单主塔清晰留缝和向上倒流的瀑布），但锐度只有 `1.28`，砖石表面偏平偏糊，更像前期概念草图。
- **全场综合第一落在 `MOSS PaxSinica V3`**：在 2.0MP 下锐度飙到 `4.32`，前景石拱桥、悬崖瀑布、中景圆顶尖塔、远景暮色山脉层层递进，而且所有倒悬瀑布严守向上流向。如果你对“单主塔留缝”有执念，**`MOSS hina R4`** 做出了 14 张里最教科书级的单塔尖对尖细缝与实拍航拍感。
- **Krea 2 的王牌是 `Kroma V7` 和 `Serendipity V30`**：`Kroma V7` 只用 **31.4 秒**就吐出一片几乎延伸到无尽地平线的哥特陶土尖塔海洋，尺度压迫感极强，且倒流瀑布和热气球比例全对；`Serendipity V30`（30.5 秒）则交出了极其漂亮的 24mm 环城阶梯拱廊纵深与暮色蓝金光影，唯一小瑕疵是中央两座尖塔几乎刚碰在一起，留缝极微。

---

## 翻车点实录：反重力瀑布与超尺度热气球

这一轮测试里最有意思的现象，是**「人像 T0 王者」到了反重力巨构里反而容易翻车**：

![巨构硬约束对照：反重力瀑布与热气球比例翻车点](/assets/img/posts/krea2-vs-moss-megastructure-eval/physics-and-scale.webp "左/上为严格遵守反重力瀑布的正面样本；下排为瀑布向下灌入缝隙与热气球比例失控的翻车样本")

- **MOSS 全部 5 款模型（5/5）100% 遵守了反重力瀑布方向**：不管是官模还是 4 个社区微调，上方倒悬城市里的瀑布全部老老实实逆重力涌向顶边、远离天空缝隙，零失误。
- **Krea 2 有 4 款人像强模被现实重力先验带偏**：在上一篇人像评测里表现炸裂的 **`Muse v3.5`**、**`IntoRealismAsian`**、**`MoodyGothic`** 和 **`大师 V31`**，在这道题里都把倒悬城市里的瀑布画成了**直接向下灌入中央天空缝隙**（尤其是 `Muse v3.5`，建筑锐利得惊人，但 4 道粗壮白瀑垂直砸向缝隙，直接违背了 `away from the gap`）。
- **尺度参照物失控**：`Moody v8SE` 的瀑布方向和砖石质感其实都对，但把热气球画大了一倍多，巨构那种“人类造物在双城面前如尘埃般渺小”的震撼感瞬间打折。

---

## 全 14 款模型约束核验总表

| 梯队 | 模型 | 架构 | 耗时 | 锐度 | 尖塔对齐与留缝 | 热气球比例 | 倒悬瀑布方向 | 简评 |
| :-: | :--- | :-: | :-: | :-: | :---: | :---: | :---: | :--- |
| **全场总冠** | `Moss-PaxSinica_V3` | MOSS | 53.9s | **4.32** | 双塔极细留缝 | 精准 | 向上（对） | 史诗级峡谷拱桥与微纹理天花板 |
| **精准并列** | `Moss-1111_hina_R4` | MOSS | 73.2s | 3.67 | **单塔清晰留缝** | 精准 | 向上（对） | 单主塔留缝教科书，极强航拍真实感 |
| **Krea2总冠** | `Krea2-Kroma-V7` | Krea 2 | **31.4s** | 2.33 | 单塔极细留缝 | 精准 | 向上（对） | 半分钟出无尽哥特塔海，物理全对 |
| **MOSS官模** | `moss_image_sft_int8` | MOSS | 59.8s | 3.25 | 双塔极细留缝 | 精准 | 向上（对） | 晚霞金蓝色彩最诗意，官模即成品 |
| **Krea2亚军** | `Krea2-serendipity_v30` | Krea 2 | **30.5s** | 2.04 | 单塔几近相触 | 精准 | 向上（对） | 24mm 环城拱廊纵深与暮色层次顶级 |
| T1 | `Moss-moodyMossMix_v20` | MOSS | 73.1s | 2.82 | 单塔针尖留缝 | 精准 | 向上（对） | 绿铜穹顶童话绘景感强，偏油画 |
| T1 | `Moss-dirtyMoss` | MOSS | 53.4s | 2.18 | 双塔清晰留缝 | 精准 | 向上（对） | 全项过关，材质略柔于 PaxSinica V3 |
| T1 | `Krea2-1125AsianV2` | Krea 2 | 30.2s | 2.47 | 单塔极细/微触 | 精准 | 向上（对） | 逻辑和锐度都稳，中景层次略单薄 |
| T1 | `krea2_turbo`（官模） | Krea 2 | 32.5s | 1.28 | 单塔清晰留缝 | 精准 | 向上（对） | 构图物理全满分，但画面偏软偏平 |
| T1- | `Moody-Krea-Mix-v8SE` | Krea 2 | 30.5s | 2.37 | 单塔微触 | **偏大** | 向上（对） | 建筑与物理都好，气球大了毁尺度 |
| T2 | `Moody-Krea2-Mix-Gothic` | Krea 2 | 30.3s | 2.18 | 单塔清晰留缝 | 精准 | **向下（错）** | 暗调质感很美，但 2 道水柱滴入缝隙 |
| T2 | `Krea2-大师-v31` | Krea 2 | 31.1s | 1.27 | 单塔微触 | 精准 | **向下（错）** | 材质偏软且左侧瀑布垂入天空 |
| T2 | `Krea2-museByStableYogi_v35` | Krea 2 | 31.3s | 2.60 | 临界微触 | 精准 | **向下（错）** | 建筑极锐，但 4 道大瀑布灌入缝隙 |
| T2 | `Krea2-intorealismAsian` | Krea 2 | 32.3s | 1.76 | 双塔偏宽 | 略大 | **向下（错）** | 现实重力先验过强，巨瀑直砸下城 |

---

## 选型结论

把两篇测评合在一起看，**MOSS-Image 和 Krea 2 的分工其实非常互补**：

- **画复杂反重力巨构、严苛空间逻辑、高细节建筑绘景（不赶时间）**：优先选 **MOSS-Image**（首推 `PaxSinica V3`、`hina R4` 或直接用官方 `sft_int8`）。虽然 2.0MP 下 25 步需要 54–73 秒，但它依托 Qwen3.5-9B 的文本理解力和扎实的全量 SFT 纹理，几乎不会在反常识物理指令上翻车。
- **高频抽卡找超尺度构图、追求 30 秒级 2.0MP 出图效率**：用 **Krea 2** 的 **`Kroma V7`** 或 **`Serendipity V30`**。半分钟就能出一张 1920×1080 的无尽巨构草稿或成品，遇到复杂反重力场景避开偏人像写实先验的 `Muse v3.5` / `IntoRealismAsian` 即可。
