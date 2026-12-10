---
title: "Krea 2 vs MOSS-Image 人物 LoRA 横评：填补上次空缺，同角色同提示词谁更能打"
date: 2026-12-10
categories: ["AI 工具"]
tags: ["ComfyUI", "模型评测", "提示词"]
description: "接上一篇人像横评留下的「MOSS + LoRA」空缺：用同一套原创角色训练集分别在 MOSS-Image-Base 和 Krea 2 Raw 上训好人物 LoRA，沿用完全相同的 9:16 构图、古风油纸伞与现代咖啡馆双场景提示词和固定种子，正面横评两套架构的官方底模与全部 14 款写实 T0 微调。"
cover: /assets/img/posts/krea2-vs-moss-character-lora-eval/scene-a-6way.webp
---

在上一篇[《Krea 2 vs MOSS-Image 人像横评》](/posts/krea2-vs-moss-portrait-eval/)里，我特意留了一处空白——当时只测了 Krea 2 叠风格 LoRA，没有放「MOSS + LoRA」这一栏。原因很现实：那会儿拿 `MOSS-Image-SFT` 当底座用 `AI-Toolkit` 训人物 LoRA，不仅锁脸不稳，还会把原底模最拿手的皮肤微纹理和织锦布料直接糊掉，跨社区微调底模泛化也很差。

这几天把 MOSS 的训练方案彻底理顺了：**训练底座从 `SFT` 切回官方 `MOSS-Image-Base`，量化统一用 `convrot8`，时间步保持 `timestep_type: shift`，最关键的是配合推理端 SLG（跳过第 22 层）在训练配置里把 `layers.22.` 排除出 LoRA 注入范围，再加上 `[512, 1024]` 双桶分辨率。**跑完实测之后，之前的「糊纹理」「画风割裂」「发饰串味」几个老毛病基本一次性清零。

既然 MOSS 这边终于能打了，我就用**完全同一套 50 张原创角色训练集**，把分别在两套架构上训好的人物 LoRA 拉到一起，严格沿用上一篇人像横评的**同构图（9:16）、同中文提示词、同随机种子、同锐度公式**，把两套架构的**官方底模 + 全部 14 款现役写实 T0 底模**完整重跑了一遍：

- **MOSS 人物 LoRA**：基于 `MOSS-Image-Base` 训练，主力测试 `step1050`
- **Krea 2 人物 LoRA**：基于 `Krea 2 Raw` 训练，主力测试 `step650`（官模额外补测了古风偏重的 `step750` 对照）

为了和上一篇的六档横排保持一一对照，主对比图从全量 14 款写实 T0 里各挑出 **3 个代表档位**同框：

1. **MOSS 官模 + LoRA**：`moss_image_sft_int8_convrot` + 人物 LoRA `step1050`（权重 `1.0`）
2. **MOSS 氛围最佳 + LoRA**：`Moody-Moss-Mix-V7.1` + 人物 LoRA `step1050`（权重 `1.0`）
3. **MOSS 纹理最佳 + LoRA**：`Moss-PaxSinica_V3` + 人物 LoRA `step1050`（权重 `1.15`，后文单讲为何要加权）
4. **Krea 2 官模 + LoRA**：`krea2_turbo_int8_convrot` + 人物 LoRA `step650`（权重 `1.0`）
5. **Krea 2 清透最佳 + LoRA**：`1125_hinaKrea2Turbo_AsianUtopian_v5.0-R4` + 人物 LoRA `step650`（权重 `1.0`）
6. **Krea 2 电影最佳 + LoRA**：`Kroma FinePorn V7` + 人物 LoRA `step650`（权重 `1.0`）

---

## 测试条件与固定变量

全部样张仍在同一台本机（**RTX 5070 Ti Laptop 12GB VRAM / 32GB RAM / ComfyUI 0.48.0**）生成。构图、分辨率、基础提示词与随机种子与[上一篇人像横评](/posts/krea2-vs-moss-portrait-eval/)完全一致，仅在两段提示词的人物开头插入对应的人物 LoRA 触发词：

| 对比维度 | MOSS-Image（MOSS v2 工作流） | Krea 2（Krea2 Turbo 工作流） |
| :--- | :--- | :--- |
| 人物 LoRA（同源 50 图） | 自训 MOSS 人物 LoRA `step1050`（`LoraLoaderModelOnly`） | 自训 Krea 2 人物 LoRA `step650`（`LoraLoader`，model/clip 均 `1.0`） |
| 文本编码器 / VAE | `qwen3.5_9b_int8_convrot` / `flux2-vae` | `qwen3vl_4b_fp8_scaled` / `qwen_image_vae` |
| 输出分辨率（9:16） | 1.2 MP（**848×1488**） | 2.0 MP（**1080×1920**） |
| 采样配置 | `er_sde + simple`，25 步，CFG `3.0`，SLG `single=22` | 默认 `euler + simple` 8 步 CFG `1.0`（`1125 R4` 用实测最优 `res_multistep + sgm_uniform` 8 步，`Kroma V7` 用精修 `euler + beta` 12 步） |
| 实测单图耗时 | **28–41 秒**（多数 30–38 秒） | **30–36 秒**（`Kroma V7` 12 步约 44–50 秒） |
| 测试场景与种子 | 场景 A 古风汉服油纸伞（Seed `2026120501`）<br>场景 B 现代自然光咖啡馆（Seed `2026120502`） | 完全一致 |

<div class="tabs">
<div class="tab-item" data-label="场景 A 提示词（古风汉服油纸伞 + 触发词）">

```text
<人物LoRA触发词>，一位年轻女子侧身而立，乌黑柔顺的长发如瀑布般垂落于肩头，几缕发丝轻拂在脸颊旁，发间点缀着细小的发饰，增添了几分古典韵味，她身穿一袭深灰色的传统汉服，衣料质感细腻，带有微微的光泽感，领口和袖口处有精致的暗纹刺绣，衣物贴合身形，勾勒出纤细的轮廓，她右手轻握一把古朴的油纸伞，伞柄为天然竹制，表面纹理清晰可见，伞面呈灰白色，边缘略显磨损，透露出岁月痕迹，伞顶装饰有黑色编织网状结构，形成独特的视觉焦点，她的姿态优雅从容，头部微微侧转，目光望向远方，眼神清澈而深邃，带着一丝淡淡的忧郁与沉思，嘴唇微启，仿佛正欲低语或沉浸在某种思绪中，整体画面以人物为主体，前景突出人物的面部轮廓、手部细节和伞柄的质感，中景呈现她半身的服饰和身体姿态，背景则是一片朦胧的自然景观，模糊的绿色植被和石墙构成柔和的虚化效果，营造出深远的空间感，构图采用经典的三分法，人物位于画面左侧，留出右侧大片空白，引导视线延伸至远处，同时利用伞柄的垂直线条与人物的斜向轮廓形成对比，增强画面的稳定性和视觉张力，光线柔和且均匀，来自左上方的漫射光使人物面部呈现出自然的明暗过渡，阴影细腻不突兀，高光集中在额角、鼻梁和手背，凸显皮肤的光滑质感，整体色调偏冷，以灰绿、深灰和墨色为主，营造出静谧、清冷且略带诗意的氛围，光影层次丰富但不过度强烈，呈现出一种电影级的胶片质感，仿佛是用专业相机在阴天室外拍摄，镜头带有轻微的颗粒感和色彩偏移，模拟真实摄影的质感，画面整体具有强烈的东方美学意蕴，融合了传统服饰、自然元素与现代审美，既像一幅工笔画，又似一张纪实摄影作品，充满故事感与情感张力，适合用于表达孤独、思念、怀旧或宁静致远的主题，画面中没有多余的装饰物或干扰元素，所有细节都服务于人物的情绪表达和环境氛围的营造，整体呈现出一种含蓄内敛、耐人寻味的艺术美感
```

</div>
<div class="tab-item" data-label="场景 B 提示词（现代自然光咖啡馆 + 触发词）">

```text
纪实人像摄影，中近景竖构图，<人物LoRA触发词>，一位二十多岁的年轻东亚女性坐在靠窗的木质咖啡馆桌旁，微微侧身看向镜头，露出自然放松的浅笑。她拥有清秀精致的亚洲五官，乌黑微卷的及肩长发在窗边逆光中呈现出细腻柔和的发丝光泽，几缕碎发自然散落在颈侧。皮肤白皙透亮，呈现真实细腻的肌肤质感、细微毛孔与自然的淡妆光泽，无过度磨皮感。她身穿一件质感柔软的米白色粗针织开衫，内搭简约浅灰棉质上衣，双手自然轻握着桌上一只温热的陶瓷手冲咖啡杯，手指形态修长自然。午后柔和的金色斜阳透过百叶窗洒在她的发梢、脸颊和毛衣纹理上，形成温暖通透的明暗光影层次与空气感，背景是浅景深柔和虚化的复古咖啡馆木质书架、绿植与点点暖光斑。使用全画幅相机与85mm f/1.8定焦镜头拍摄，自然胶片色彩、轻柔颗粒感、丰富的高光与暗部细节，电影感真实写实摄影风格，非网红滤镜，非塑料感皮肤。
```

</div>
</div>

---

## 场景 A：古风汉服油纸伞（本命主场）

这套人物 LoRA 的原始素材本身以古风人像为主，场景 A 直接考察两套架构在**本命古风语境下的锁脸还原度、超长中文构图指令遵循（侧身远眺 + 三分法留白），以及人物 LoRA 是否吃掉原底模的织锦与竹伞纹理**。

![场景 A 六档人物 LoRA 横向对比：MOSS 官模/Moody V7.1/PaxSinica V3 vs Krea 2 官模/1125 R4/Kroma V7](/assets/img/posts/krea2-vs-moss-character-lora-eval/scene-a-6way.webp "场景 A 六档人物 LoRA 横向对比（点击图片可查看大图）")

同样可以通过选项卡切换查看 6 张单图 1:1 细节：

<div class="tabs">
<div class="tab-item" data-label="1. MOSS 官方 + LoRA">

![MOSS 官方底模加人物 LoRA 古风油纸伞](/assets/img/posts/krea2-vs-moss-character-lora-eval/a-moss-official.webp "MOSS 官方 sft_int8 + 人物 LoRA step1050 · 25步 · 848×1488")

</div>
<div class="tab-item" data-label="2. MOSS Moody V7.1 + LoRA">

![MOSS Moody V7.1 加人物 LoRA 古风油纸伞](/assets/img/posts/krea2-vs-moss-character-lora-eval/a-moss-moody-v71.webp "MOSS 氛围最佳 Moody V7.1 + 人物 LoRA step1050 · 25步 · 848×1488")

</div>
<div class="tab-item" data-label="3. MOSS PaxSinica V3 + LoRA">

![MOSS PaxSinica V3 加人物 LoRA 古风油纸伞](/assets/img/posts/krea2-vs-moss-character-lora-eval/a-moss-paxsinica-v3.webp "MOSS 纹理最佳 PaxSinica V3 + 人物 LoRA step1050(权重1.15) · 25步 · 848×1488")

</div>
<div class="tab-item" data-label="4. Krea 2 官方 + LoRA">

![Krea 2 官方底模加人物 LoRA 古风油纸伞](/assets/img/posts/krea2-vs-moss-character-lora-eval/a-krea2-official.webp "Krea 2 官方 krea2_turbo + 人物 LoRA step650 · 8步 · 1080×1920")

</div>
<div class="tab-item" data-label="5. Krea 2 1125 R4 + LoRA">

![Krea 2 1125 R4 加人物 LoRA 古风油纸伞](/assets/img/posts/krea2-vs-moss-character-lora-eval/a-krea2-1125-r4.webp "Krea 2 清透最佳 1125 R4 + 人物 LoRA step650 · res_multistep 8步 · 1080×1920")

</div>
<div class="tab-item" data-label="6. Krea 2 Kroma V7 + LoRA">

![Krea 2 Kroma V7 加人物 LoRA 古风油纸伞](/assets/img/posts/krea2-vs-moss-character-lora-eval/a-krea2-kroma-v7.webp "Krea 2 电影最佳 Kroma V7 + 人物 LoRA step650 · euler+beta 12步 · 1080×1920")

</div>
</div>

6 张图摆成一排，第一眼最直观的震撼其实是**两套完全不同的架构、6 个差异极大的微调底模，画出来的全都是同一个人**，没有出现之前担心的「换个架构就变陌生人」或「挂上 LoRA 画面崩坏」的情况。拆开细看，两边的性格区别很清楚：

- **官模对决，MOSS 依然略占上风，但 Krea 2 官模挂人物 LoRA 后进步极大**：上一篇裸跑时 Krea 2 官方 `krea2_turbo` 锐度只有 `1.39`，偏淡偏软；这次挂上 `step650` 后锐度直接跳到 `2.19`（`+58%`），锁脸和古风气质瞬间立住。不过和 MOSS 官模 `sft_int8 + step1050`（锐度 `2.67`）放一起对比，MOSS 官模的深灰织锦层次、水墨雾景与清冷眼神还是更厚重一些；Krea 2 官模若换成 `step750`，古风瓷白柔光更浓、锐度会降到 `1.85`，综合不如 `step650` 干净。
- **MOSS 的 `Moody V7.1` 与 `PaxSinica V3 (1.15)` 彻底洗刷了“MOSS 挂 LoRA 毁纹理”的印象**：`Moody V7.1` 的真丝缎面光泽、冷青灰树影与侧眸沉思几乎就是电影剧照；`PaxSinica V3` 更夸张——暗纹织锦提花的立体度全场独一档，锐度守在 `3.99`（对比裸模 `4.16` 几乎零损耗）。另外没放进六栏的 **`Moss-1111_hina_R4`** 同样表现炸裂，场景 A 锐度 `3.84`，发丝与白玉发饰极脆，走的是明亮纪实古风路线。
- **Krea 2 的 `1125 R4` 和 `Kroma V7` 把 2.0MP 原生分辨率的精致度拉满了**：这两款和 `Moody Gothic`、`serendipity v30` 一样，都老老实实守住了长提示词里的「侧身远眺、三分法留白」（顺便提一嘴，`Muse v3.5`、`flashjav1` 和 `Moody v8SE` 在这一题里虽然锐度高达 `3.40–3.67`，但视线都会偏向看镜头，少了点原词里的疏离感）。其中 **`1125 R4`** 只要 8 步（31 秒）就能给出极通透的东亚骨相与发丝锐度（`3.23`）；**`Kroma V7`** 跑 12 步（50 秒）景深虚化最奶油，所以全图高通锐度数字（`2.33`）看起来不高，但 1:1 放大看皮肤微纹理和侧颜骨相，是我这批 Krea 2 图里最耐看的一张。

---

## 场景 B：现代自然光咖啡馆（脱古装泛化大考）

这套人物 LoRA 的训练集以古风为主，现代场景最怕两件事：**一是「发饰串味」**（莫名其妙顶着古风发簪、流苏进咖啡馆），**二是「磨皮网红滤镜」**（把古风数据集里的柔光白皮硬搬到现代阳光下，破坏真实皮肤质感）。

![场景 B 六档人物 LoRA 横向对比：MOSS 官模/Moody V7.1/PaxSinica V3 vs Krea 2 官模/1125 R4/Kroma V7](/assets/img/posts/krea2-vs-moss-character-lora-eval/scene-b-6way.webp "场景 B 六档人物 LoRA 横向对比（点击图片可查看大图）")

切换下方选项卡可逐张检查现代光影、针织毛衣质感与手部细节：

<div class="tabs">
<div class="tab-item" data-label="1. MOSS 官方 + LoRA">

![MOSS 官方底模加人物 LoRA 现代自然光咖啡馆](/assets/img/posts/krea2-vs-moss-character-lora-eval/b-moss-official.webp "MOSS 官方 sft_int8 + 人物 LoRA step1050 · 25步 · 848×1488")

</div>
<div class="tab-item" data-label="2. MOSS Moody V7.1 + LoRA">

![MOSS Moody V7.1 加人物 LoRA 现代自然光咖啡馆](/assets/img/posts/krea2-vs-moss-character-lora-eval/b-moss-moody-v71.webp "MOSS 氛围最佳 Moody V7.1 + 人物 LoRA step1050 · 25步 · 848×1488")

</div>
<div class="tab-item" data-label="3. MOSS PaxSinica V3 + LoRA">

![MOSS PaxSinica V3 加人物 LoRA 现代自然光咖啡馆](/assets/img/posts/krea2-vs-moss-character-lora-eval/b-moss-paxsinica-v3.webp "MOSS 纹理最佳 PaxSinica V3 + 人物 LoRA step1050(权重1.15) · 25步 · 848×1488")

</div>
<div class="tab-item" data-label="4. Krea 2 官方 + LoRA">

![Krea 2 官方底模加人物 LoRA 现代自然光咖啡馆](/assets/img/posts/krea2-vs-moss-character-lora-eval/b-krea2-official.webp "Krea 2 官方 krea2_turbo + 人物 LoRA step650 · 8步 · 1080×1920")

</div>
<div class="tab-item" data-label="5. Krea 2 1125 R4 + LoRA">

![Krea 2 1125 R4 加人物 LoRA 现代自然光咖啡馆](/assets/img/posts/krea2-vs-moss-character-lora-eval/b-krea2-1125-r4.webp "Krea 2 清透最佳 1125 R4 + 人物 LoRA step650 · res_multistep 8步 · 1080×1920")

</div>
<div class="tab-item" data-label="6. Krea 2 Kroma V7 + LoRA">

![Krea 2 Kroma V7 加人物 LoRA 现代自然光咖啡馆](/assets/img/posts/krea2-vs-moss-character-lora-eval/b-krea2-kroma-v7.webp "Krea 2 电影最佳 Kroma V7 + 人物 LoRA step650 · euler+beta 12步 · 1080×1920")

</div>
</div>

这一组测完，结果比我预想得还要好：

- **两边全系 14 款写实 T0 全部做到现代零发簪泄漏**：在不含训练集同款构图的自然光咖啡馆里，不管是 MOSS 还是 Krea 2，披肩微卷长发、米白粗针织开衫和陶瓷咖啡杯都非常干净，没有出现一张漏出白玉花簪或汉服衣领的翻车样本。
  - *不过这里要补充一条我之前额外测雨夜咖啡馆时踩过的坑*：如果你的现代提示词**恰好撞上训练集里某张现代样图的构图元素**，即便你在词里写了「无任何发饰」，Krea 2 因为 Turbo 推理是 `CFG 1.0`（无负向引导），还是容易把原图里的发夹记忆拉回来；MOSS 靠 `CFG 3.0 + SLG + Qwen3.5 9B` 在「反向约束服从」上容错率明显更高。
- **自然笑意与氛围感，MOSS 偏“温柔日系午后”，Krea 2 偏“高像素通透写真”**：
  - MOSS 这三张（尤其 `Moody V7.1` 和 `PaxSinica V3`）窗边暖阳的空气感很柔和，端杯子的手指形态自然，脸部带有恰到好处的淡粉血色，完全告别了老版 MOSS LoRA 发灰发糊的毛病。
  - Krea 2 这边 **`1125 R4`** 是场景 B 的绝对惊喜：30 秒直出 `1080×1920`，逆光发丝根根分明、眼眸通透度与脸部细节锐度全场最高（高通锐度 `2.97`，仅次于更偏锐利写实的 `Muse v3.5` 的 `3.12`）；**`Kroma V7`** 则保持了最稳的电影暖色调和最贴近原设的骨相还原。

---

## 重点验证：MOSS 新 LoRA 到底还毁不毁画质？强微纹理底模怎么调权重？

上一篇人像文之所以暂缓评测 MOSS + LoRA，核心痛点就是**“叠完人物 LoRA 会把原底模的皮肤质感与布料纹理拖垮”**。所以这次我专门抽了两组「裸底模 vs 叠加人物 LoRA」的同种子前后对比——左边是 MOSS 的 `Moody V7.1`，右边是 Krea 2 的 `1125 R4`：

![裸底模 vs 叠加人物 LoRA 前后对比：MOSS Moody V7.1 与 Krea 2 1125 R4](/assets/img/posts/krea2-vs-moss-character-lora-eval/lora-before-after-b.webp "场景 B 裸底模 vs 叠加人物 LoRA 前后效果对比")

看图就很清楚了：**在正确的 `MOSS-Image-Base` + 跳过 `layers.22.` 训练配方下，MOSS 人物 LoRA 已经彻底不再拖累底模画质。**

1. **不仅没糊纹理，锐度反而双双抬升**：`Moody V7.1` 挂上人物 LoRA `step1050` 后，场景 B 锐度从裸模的 `1.96` 升到 `2.43`（`+24%`），场景 A 从 `2.86` 升到 `3.21`（`+12%`），毛衣针织纹路、百叶窗暖光和逆光发丝完整继承了底模风格；Krea 2 `1125 R4` 同样从 `2.17` 升至 `2.97`（`+37%`），两套架构都已经做到了「只换脸、不毁底模审美」。
2. **MOSS 遇到强风格/强微纹理底模，把权重微调到 `1.10–1.15` 有奇效**：这点在 `PaxSinica V3` 上体现得最典型。下面把 MOSS 官模裸/挂对比和 `PaxSinica V3` 的 `1.0` vs `1.15` 权重并排放在场景 A 里：

![MOSS 官模裸挂对比与 PaxSinica V3 权重 1.0 vs 1.15 对比](/assets/img/posts/krea2-vs-moss-character-lora-eval/moss-detail-weight-probe.webp "左两栏为 MOSS 官模裸/挂对比；右两栏为 PaxSinica V3 在人物 LoRA 权重 1.0 与 1.15 下的脸型收敛效果")

- `PaxSinica V3` 本身的写实骨相先验极强，挂 `1.0` 权重时虽然织锦刺绣炸裂（锐度 `4.08`），但下颌和面颊会被底模拉得比人物原设略圆润一点；
- 把人物 LoRA 权重轻推到 **`1.15`** 之后，鹅蛋脸线条、鼻梁精致度和清冷眼神立刻完整收回，而全图锐度依然保持在 `3.99`，**没有出现常见过拟合的焦化伪影或皮肤油腻感**。日常在 MOSS 阵营里如果遇到 `PaxSinica V3` 这类强先验微调，直接给 `1.10–1.15` 会稳得多。

---

## 全量 14 款写实 T0 + 官模实测数据汇总

除了上面挑进六档对比的 6 位代表，这次实际上把本地现役全部 **5 款 MOSS 写实 T0** 和 **9 款 Krea 2 写实 T0** 都用相同提示词和种子跑了一遍，完整数据列在这里方便按口味翻牌：

| 架构 | 模型（含采样 / 权重备注） | 分辨率 | 实测耗时 | 场景 A 锐度（裸→+LoRA） | 场景 B 锐度（裸→+LoRA） | 实测表现简评 |
| :-: | :--- | :-: | :-: | :-: | :-: | :--- |
| **MOSS** | **`Moody-Moss-Mix-V7.1`**（`1.0`） | 848×1488 | 36–39s | 2.86 → **3.21** | 1.96 → **2.43** | **MOSS 综合氛围冠军**：光影厚重、古今通吃、锁脸极稳 |
| **MOSS** | **`Moss-PaxSinica_V3`**（**`1.15`**） | 848×1488 | 28–29s | 4.16 → **3.99** | 2.73 → **2.57** | **MOSS 微纹理冠军**：织锦毛衣细节独一档，加权至 `1.15` 骨相最准（`1.0` 时为 `4.08 / 2.64` 但略圆脸） |
| **MOSS** | **`Moss-1111_hina_R4`**（`1.0`） | 848×1488 | 36–41s | 3.95 → **3.84** | 2.61 → **2.58** | **MOSS 纪实锐度黑马**：全库最明亮通透的真机抓拍感，脸部极脆 |
| **MOSS** | **`moss_image_sft_int8`（官模）**（`1.0`） | 848×1488 | 31–38s | 3.46 → **2.67** | 1.69 → **1.97** | **黄金锁脸标尺**：骨相最贴近训练集原貌，场景 A 略带古典柔雾 |
| **MOSS** | **`Moss-dirtyMoss`**（`1.0`） | 848×1488 | 30–33s | 3.03 → **3.07** | 1.91 → **2.10** | 温柔胶片柔光风，锁脸稳、出图快，立体反差略温和于 `Moody V7.1` |
| **Krea 2** | **`1125 AsianUtopian R4`**（`res_multi+sgm 8步`） | 1080×1920 | 30–31s | 2.58 → **3.23** | 2.17 → **2.97** | **Krea 2 综合效率冠军**：半分钟出 2MP 清透大片，古今双优且严守远眺构图 |
| **Krea 2** | **`Kroma FinePorn V7`**（`euler+beta 12步`） | 1080×1920 | 44–50s | 1.62 → **2.33** | 1.77 → **2.21** | **Krea 2 电影质感冠军**：最像胶片剧照、极高锁脸度、奶油景深零 AI 味 |
| **Krea 2** | **`MuseByStableYogi v3.5`**（8 步） | 1080×1920 | 31–35s | 2.59 → **3.67** | 2.63 → **3.12** | **Krea 2 锐度冠军**：发丝与逆光毛孔极脆；场景 A 略偏看镜头 |
| **Krea 2** | **`Moody-Krea2-Mix-Gothic`**（8 步） | 1080×1920 | 32–35s | — → **3.45** | — → **2.65** | 冷调清冷立体感极强，古风暗调剧照表现紧追前二 |
| **Krea 2** | **`IntoRealism flashjav1`**（8 步） | 1080×1920 | 31–33s | 2.38 → **3.40** | 2.04 → **2.75** | 极致真实素人抓拍质感，现代场景烟火气很足；场景 A 略偏看镜头 |
| **Krea 2** | **`Moody-Krea-Mix-v8SE`**（8 步） | 1080×1920 | 31–35s | — → **2.65** | — → **2.33** | 清冷文艺胶片均衡派，锁脸高且自然 |
| **Krea 2** | **`serendipity v30`**（8 步） | 1080×1920 | 31–36s | — → **2.40** | — → **1.98** | 构图调度极稳（严格三分法远眺），材质相对柔和 |
| **Krea 2** | **`大师 pornmaster v31`**（8 步） | 1080×1920 | 30–35s | — → **2.37** | — → **1.90** | 瓷白锁脸稳，但整体偏粉嫩柔肤，锐度落后于前五 |
| **Krea 2** | **`krea2_turbo`（官模）**（`s650` / `s750`） | 1080×1920 | 30–35s | 1.39 → **2.19** / 1.85 | 1.12 → **1.71** / 1.61 | 挂人物 LoRA 后比裸模明显好转，但依然偏柔雾，上限远不如社区 T0 |

*(注：锐度指标沿用上一篇完全相同的全图高斯高通能量均值，受画面景深虚化面积影响明显——例如 `Kroma V7` 大光圈虚化奶油，因此数值偏低但主体面部极清，最终评价仍以 1:1 原图观感为准。)*

---

## 补测后的新结论：现在两套架构该怎么搭人物 LoRA？

把这篇补测接回[上一篇人像横评](/posts/krea2-vs-moss-portrait-eval/)，原先「MOSS 只适合裸模直出、玩 LoRA 只能靠 Krea 2」的旧结论现在可以正式翻篇了——**MOSS 在换回 `Base` 底模训 LoRA 之后，人物 LoRA 的实用度已经彻底追上第一梯队**，两边重新回到各自擅长的分工：

- **只用官方底模、看重复杂中文长指令/否定约束（防串味）、或者偏爱东方水墨织锦厚重感**：选 **MOSS + 人物 LoRA**。官模直出比 Krea 2 官模更干净锐利；搭社区底模主推 **`Moody V7.1`**（电影氛围）、**`1111_hina_R4`**（纪实通透）或 **`PaxSinica V3` 配合 `1.15` 权重**（顶级布料与皮肤微纹理）。
- **追求 30 秒直出 2.0MP 高分辨写真、极致通透逆光或奶油胶片景深**：选 **Krea 2 + 人物 LoRA**。别停留在官模，直接上 **`1125 AsianUtopian R4`**（`res_multistep + sgm_uniform 8步`，速度画质通吃）或 **`Kroma V7`**（`euler + beta 12步`，电影感上限）；喜欢极脆毛孔锐度还可以顺手备着 `Muse v3.5` 和 `Moody Gothic`。

这一系列三篇横评（[人像裸模与风格 LoRA 篇](/posts/krea2-vs-moss-portrait-eval/)、[反重力巨构场景篇](/posts/krea2-vs-moss-megastructure-eval/)，加上这篇人物 LoRA 补测）算把本地 Krea 2 与 MOSS-Image 两套主力工作流的底细摸透了。如果你也正在用 `AI-Toolkit` 给 MOSS 训人物 LoRA，记住核心三件事就行：**底模一定要选 `MOSS-Image-Base`、`ignore_if_contains` 排除 `layers.22.`、步数宁可保守一点别过拟合**，剩下的交给好的社区微调底模发挥就好。
