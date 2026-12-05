---
title: "Krea 2 vs MOSS-Image 人像横评：同提示词下，官模、最佳微调与 LoRA 加成差距有多大"
date: 2026-12-05
categories: ["AI 工具"]
tags: ["ComfyUI", "模型评测", "提示词"]
description: "在 RTX 5070 Ti 12GB 本机上，用完全相同的中文古风与现代自然光人像提示词，正面对比 MOSS-Image 与 Krea 2 的官方底模、各自最佳社区微调，以及 Krea 2 叠加 CC 人像 LoRA 后的上限差异。"
cover: /assets/img/posts/krea2-vs-moss-portrait-eval/scene-b-5way.webp
---

前两天把本地硬盘里囤的几十个 **Krea 2** 和二十多个 **MOSS-Image** 模型集中清了一遍，顺手用固定种子和统一工作流各跑了一轮全量摸底。清理完各自的 T2 淘汰模型之后，自然冒出一个很直接的问题：

**同样是现在本地生图体验最顺手的两套国产/开源新架构，给它们喂一模一样的中文人像长提示词，Krea 2 和 MOSS 到底谁更强？社区微调比官方底模能拉开多少？挂上成熟的人像 LoRA 之后又会差多少？**

这篇文章把同一套测试条件下的 **5 个关键档位**拉到同一个画框里正面对比：

1. **MOSS 官方底模**：`moss_image_sft_int8_convrot`
2. **MOSS 最佳社区微调**：`Moss-PaxSinica_V3_int8_convrot`
3. **Krea 2 官方底模**：`krea2_turbo_int8_convrot`
4. **Krea 2 裸底模最佳**：`MuseByStableYogi v3.5`（`Krea2-museByStableYogi_v35Int8Extended_v35_int8_convrot`）
5. **Krea 2 + LoRA 最佳**：`Kroma V7` + `krea2-Cc风情万种-人像`（权重 `1.0`）

> **为什么没有「MOSS + LoRA」这一栏？**
> 目前 MOSS-Image 的 LoRA 生态还处在很早期，无论是社区现成的风格 LoRA，还是我自己用 `AI-Toolkit` 训的几轮人像 LoRA，实测效果都还不够理想——融合自然度不稳定，很容易破坏原底模细腻的皮肤与布料纹理，或者出现画风割裂。相比之下，Krea 2 生态里已经有不少成熟可用的人像/光影风格 LoRA，因此本次专门给 Krea 2 增加了一栏「最佳底模 + LoRA」作为上限参考，MOSS 这边则等后续 LoRA 训练方案与生态成熟后再补测。

---

## 测试条件与固定变量

所有样张都在同一台机器（**RTX 5070 Ti Laptop 12GB VRAM / 32GB RAM / ComfyUI 0.47.0**）上生成。两套架构各自沿用日常最稳的原配工作流与推荐分辨率，并统一成相同的 **9:16 竖构图**、**完全相同的中文提示词**和**相同随机种子**：

| 对比维度 | MOSS-Image（MOSS v2 工作流） | Krea 2（Krea2 Turbo 工作流） |
| :--- | :--- | :--- |
| 文本编码器 | `qwen3.5_9b_int8_convrot`（`moss_image`） | `qwen3vl_4b_fp8_scaled`（`krea2`） |
| VAE | `flux2-vae` | `qwen_image_vae` |
| 输出分辨率 | 9:16 · 1.2 MP（**848×1488**） | 9:16 · 2.0 MP（**1080×1920**） |
| 采样配置 | `er_sde + simple`，25 步，CFG `3.0`，SLG `single=22` | `euler + simple`，8 步，CFG `1.0`，ZeroOut 负条件 |
| 实测单图耗时 | **32–40 秒**（纯 `int8_convrot` 约 32–33 秒） | **29–34 秒**（叠加 LoRA 约 32–34 秒） |
| 测试场景 | A 组古风汉服油纸伞（Seed `2026120501`）<br>B 组现代自然光咖啡馆（Seed `2026120502`） | 完全一致 |

顺带提一个先验结论：两套架构的官方 `int8_convrot` 量化版本和原版高精度权重（如 MOSS 的 `bf16`）在肉眼画质上几乎无差别（A 组 PSNR 达 `30.18 dB`），速度却能快 2 倍以上，所以本次所有参评模型统一采用 `int8_convrot` 版本。

<div class="tabs">
<div class="tab-item" data-label="场景 A 提示词（古风汉服油纸伞）">

```text
一位年轻女子侧身而立，乌黑柔顺的长发如瀑布般垂落于肩头，几缕发丝轻拂在脸颊旁，发间点缀着细小的发饰，增添了几分古典韵味，她身穿一袭深灰色的传统汉服，衣料质感细腻，带有微微的光泽感，领口和袖口处有精致的暗纹刺绣，衣物贴合身形，勾勒出纤细的轮廓，她右手轻握一把古朴的油纸伞，伞柄为天然竹制，表面纹理清晰可见，伞面呈灰白色，边缘略显磨损，透露出岁月痕迹，伞顶装饰有黑色编织网状结构，形成独特的视觉焦点，她的姿态优雅从容，头部微微侧转，目光望向远方，眼神清澈而深邃，带着一丝淡淡的忧郁与沉思，嘴唇微启，仿佛正欲低语或沉浸在某种思绪中，整体画面以人物为主体，前景突出人物的面部轮廓、手部细节和伞柄的质感，中景呈现她半身的服饰和身体姿态，背景则是一片朦胧的自然景观，模糊的绿色植被和石墙构成柔和的虚化效果，营造出深远的空间感，构图采用经典的三分法，人物位于画面左侧，留出右侧大片空白，引导视线延伸至远处，同时利用伞柄的垂直线条与人物的斜向轮廓形成对比，增强画面的稳定性和视觉张力，光线柔和且均匀，来自左上方的漫射光使人物面部呈现出自然的明暗过渡，阴影细腻不突兀，高光集中在额角、鼻梁和手背，凸显皮肤的光滑质感，整体色调偏冷，以灰绿、深灰和墨色为主，营造出静谧、清冷且略带诗意的氛围，光影层次丰富但不过度强烈，呈现出一种电影级的胶片质感，仿佛是用专业相机在阴天室外拍摄，镜头带有轻微的颗粒感和色彩偏移，模拟真实摄影的质感，画面整体具有强烈的东方美学意蕴，融合了传统服饰、自然元素与现代审美，既像一幅工笔画，又似一张纪实摄影作品，充满故事感与情感张力，适合用于表达孤独、思念、怀旧或宁静致远的主题，画面中没有多余的装饰物或干扰元素，所有细节都服务于人物的情绪表达和环境氛围的营造，整体呈现出一种含蓄内敛、耐人寻味的艺术美感
```

</div>
<div class="tab-item" data-label="场景 B 提示词（现代自然光咖啡馆）">

```text
纪实人像摄影，中近景竖构图，一位二十多岁的年轻东亚女性坐在靠窗的木质咖啡馆桌旁，微微侧身看向镜头，露出自然放松的浅笑。她拥有清秀精致的亚洲五官，乌黑微卷的及肩长发在窗边逆光中呈现出细腻柔和的发丝光泽，几缕碎发自然散落在颈侧。皮肤白皙透亮，呈现真实细腻的肌肤质感、细微毛孔与自然的淡妆光泽，无过度磨皮感。她身穿一件质感柔软的米白色粗针织开衫，内搭简约浅灰棉质上衣，双手自然轻握着桌上一只温热的陶瓷手冲咖啡杯，手指形态修长自然。午后柔和的金色斜阳透过百叶窗洒在她的发梢、脸颊和毛衣纹理上，形成温暖通透的明暗光影层次与空气感，背景是浅景深柔和虚化的复古咖啡馆木质书架、绿植与点点暖光斑。使用全画幅相机与85mm f/1.8定焦镜头拍摄，自然胶片色彩、轻柔颗粒感、丰富的高光与暗部细节，电影感真实写实摄影风格，非网红滤镜，非塑料感皮肤。
```

</div>
</div>

---

## 场景 A：古风汉服油纸伞

这一组直接沿用了 `MOSS v2` 工作流里自带的超长中文古风提示词，重点考察**超长中文语义遵循、传统织锦与刺绣质感、竹制油纸伞细节，以及东亚古典骨相与氛围感**。

![场景 A 五档横向对比：MOSS 官方、MOSS 最佳、Krea 2 官方、Krea 2 裸模最佳、Krea 2 加 LoRA 最佳](/assets/img/posts/krea2-vs-moss-portrait-eval/scene-a-5way.webp "场景 A 横向对比（点击图片可查看大图）")

如果想逐张检查面部肤质、刺绣暗纹和手部细节，可以点开下面的选项卡切换单张大图：

<div class="tabs">
<div class="tab-item" data-label="1. MOSS 官方">

![MOSS 官方底模古风汉服人像](/assets/img/posts/krea2-vs-moss-portrait-eval/a-moss-official.webp "MOSS 官方 sft_int8 · 25步 · 848×1488")

</div>
<div class="tab-item" data-label="2. MOSS 最佳（PaxSinica V3）">

![MOSS 最佳微调 PaxSinica V3 古风汉服人像](/assets/img/posts/krea2-vs-moss-portrait-eval/a-moss-best.webp "MOSS 最佳微调 PaxSinica V3 · 25步 · 848×1488")

</div>
<div class="tab-item" data-label="3. Krea 2 官方">

![Krea 2 官方底模古风汉服人像](/assets/img/posts/krea2-vs-moss-portrait-eval/a-krea2-official.webp "Krea 2 官方 krea2_turbo · 8步 · 1080×1920")

</div>
<div class="tab-item" data-label="4. Krea 2 裸模最佳（Muse v3.5）">

![Krea 2 裸模最佳 Muse v3.5 古风汉服人像](/assets/img/posts/krea2-vs-moss-portrait-eval/a-krea2-best-bare.webp "Krea 2 裸模最佳 Muse v3.5 · 8步 · 1080×1920")

</div>
<div class="tab-item" data-label="5. Krea 2 + LoRA 最佳（Kroma V7 + CC人像）">

![Krea 2 最佳 LoRA 组合 Kroma V7 加 CC人像 古风汉服人像](/assets/img/posts/krea2-vs-moss-portrait-eval/a-krea2-best-lora.webp "Krea 2 + LoRA 最佳：Kroma V7 + CC风情万种-人像(1.0) · 8步 · 1080×1920")

</div>
</div>

这一轮对比下来，几个差异非常直观：

- **官方底模对决，MOSS 明显占优**：MOSS 官方 `sft_int8` 对超长中文提示词吃得非常透——三分法留白、深灰织锦光泽、伞顶黑色编织网、冷灰绿阴天胶片感一步到位；而 Krea 2 官方 `krea2_turbo` 构图虽然也很守规矩，但画面整体偏淡偏软，布料暗纹与光影纵深弱了一截。
- **裸底模上限，两者打成不同流派的平手**：
  - **MOSS `PaxSinica V3`** 是全库微纹理最扎实的一个（衣料织锦反光、发丝细节、油纸伞磨损边缘都极具电影厚重感，几乎没有“塑料味”）；如果你更偏爱高级美人颜或极致纪实感，MOSS 阵营的 `dirtyMoss` 和 `1111_hina_R4` 也处在同梯队。
  - **Krea 2 `Muse v3.5`（裸模）** 则把 Krea 2 原生 2.0MP 分辨率的优势拉满了：1080×1920 下锁骨细痣、眼睫毛、领口刺绣和伞边破损细节极其锐利干净，丝毫不输 MOSS 最佳微调。
- **Krea 2 挂上 `CC风情万种-人像` 后，质感从“写真”变成“剧照特写”**：在参与实测的 9 款 Krea 2 底模里，`Kroma V7 + CC人像` 是综合表现最稳的一组——它是少数在 `1.0` 权重下依然老老实实保持「侧身望向远方」古典意境、没有强行改成直视镜头的组合，皮肤细微毛孔与竹伞质感都很自然，且 100% 放大零伪影。

---

## 场景 B：现代自然光咖啡馆

第二组换成日常更常用的现代写实人像：窗边百叶窗斜阳、发丝逆光、米白粗针织开衫、真实肤质与双手端咖啡杯。

![场景 B 五档横向对比：MOSS 官方、MOSS 最佳、Krea 2 官方、Krea 2 裸模最佳、Krea 2 加 LoRA 最佳](/assets/img/posts/krea2-vs-moss-portrait-eval/scene-b-5way.webp "场景 B 横向对比（点击图片可查看大图）")

同样可以通过选项卡切换查看五张单图细节：

<div class="tabs">
<div class="tab-item" data-label="1. MOSS 官方">

![MOSS 官方底模现代自然光人像](/assets/img/posts/krea2-vs-moss-portrait-eval/b-moss-official.webp "MOSS 官方 sft_int8 · 25步 · 848×1488")

</div>
<div class="tab-item" data-label="2. MOSS 最佳（PaxSinica V3）">

![MOSS 最佳微调 PaxSinica V3 现代自然光人像](/assets/img/posts/krea2-vs-moss-portrait-eval/b-moss-best.webp "MOSS 最佳微调 PaxSinica V3 · 25步 · 848×1488")

</div>
<div class="tab-item" data-label="3. Krea 2 官方">

![Krea 2 官方底模现代自然光人像](/assets/img/posts/krea2-vs-moss-portrait-eval/b-krea2-official.webp "Krea 2 官方 krea2_turbo · 8步 · 1080×1920")

</div>
<div class="tab-item" data-label="4. Krea 2 裸模最佳（Muse v3.5）">

![Krea 2 裸模最佳 Muse v3.5 现代自然光人像](/assets/img/posts/krea2-vs-moss-portrait-eval/b-krea2-best-bare.webp "Krea 2 裸模最佳 Muse v3.5 · 8步 · 1080×1920")

</div>
<div class="tab-item" data-label="5. Krea 2 + LoRA 最佳（Kroma V7 + CC人像）">

![Krea 2 最佳 LoRA 组合 Kroma V7 加 CC人像 现代自然光人像](/assets/img/posts/krea2-vs-moss-portrait-eval/b-krea2-best-lora.webp "Krea 2 + LoRA 最佳：Kroma V7 + CC风情万种-人像(1.0) · 8步 · 1080×1920")

</div>
</div>

到了现代自然光场景，两套架构的风格分化一下就拉开了：

- **MOSS 偏“清新日系自然光抓拍”**：无论是官方 `sft_int8` 还是 `PaxSinica V3`，曝光更亮、笑容更松弛，皮肤白皙透亮且带有自然的日光高光，`PaxSinica V3` 的针织毛绒感和窑变陶杯细节尤其扎实，双手形态非常自然。
- **Krea 2 裸模在立体布光上更有“相机镜头感”**：
  - 官方 `krea2_turbo` 裸模虽然还是略显清淡，但百叶窗侧逆光和室内景深已经很有氛围；
  - `Muse v3.5` 裸模直接把表现拉高一个档次——颧骨上的微细雀斑和自然反光、飘着热气的咖啡杯、层次分明的窗边木质百叶窗，单靠裸底模就已经非常能打。
- **`Kroma V7 + CC人像` 直接把现代光影氛围推到天花板**：柔和的午后暖阳、耳侧逆光碎发、锁骨与毛衣的细腻明暗过渡，在现代情绪人像上几乎是降维打击，而且依然保持着 32 秒出 1080×1920 的高效率。

---

## Krea 2 的 LoRA 加成有多大？以及为什么暂不测 MOSS + LoRA

为了把 LoRA 的作用看得更清楚，我把同一场景下「裸底模 vs 加 `CC风情万种-人像（1.0）`」的前后变化单独抽了两组出来——左边是平平无奇的 Krea 2 官方底模，右边是主打极致素颜真实感的 `IntoRealismAsian`：

![Krea 2 叠加 CC 风情万种人像 LoRA 前后对比](/assets/img/posts/krea2-vs-moss-portrait-eval/krea2-lora-effect.webp "Krea 2 叠加 CC风情万种-人像(1.0) 前后效果对比（场景 B）")

这张前后对比图基本说明了 Krea 2 LoRA 的真实威力，也顺带暴露了两个实操中必须注意的细节：

1. **对弱底模是脱胎换骨，对纪实底模是神级化学反应**：官方 `krea2_turbo` 挂上 CC 人像后，从略显平淡的直出图直接升级成通透的杂志大片；而更惊喜的是 `IntoRealismAsian`——它裸跑时偏向普通路人抓拍，叠上 CC 人像后**竟然完整保留了毫无 AI 模板味的真实笑容与自然骨相**，同时吃进了顶级的百叶窗暖光和热气咖啡细节，是整批 36 张图里最像真实摄影师实拍的一张。
2. **权重给满 `1.0` 会有「同脸」和「抢构图」副作用**：当权重开到 `1.0` 时，CC 人像的风格拉扯力非常强——测试的 9 款 Krea 2 底模里，有大半在场景 B 被统一拉成了“低丸子头 + 微微歪头 + 同款精致微忧郁美人脸”，场景 A 里的“侧身远眺”也被掰成了“回眸直视镜头”。另外在 `Muse v3.5` 这种本身锐度极高的底模上硬叠 `1.0` 权重，场景 A 的脸颊和衣襟还会出现细碎的白色斑点伪影。**日常搭配社区微调底模时，把这类风格 LoRA 降到 `0.65–0.80` 会稳得多。**
3. **关于 MOSS 的 LoRA 现状**：MOSS-Image 目前在全量 SFT 微调底模上已经非常成熟（比如 `PaxSinica V3`、`dirtyMoss`、`1111_hina_R4`、`moodyMossMix` 这几个 5GB 左右的量化底模直出就已经极强），但在 **LoRA 层面确实明显落后于 Krea 2**。现阶段无论是社区放出的风格 LoRA，还是本地自己跑 `AI-Toolkit` 训的人像 LoRA，要么融合生硬、吃掉原底模干净的微纹理，要么在不同微调底模之间泛化很差。与其硬塞一个观感拉胯的「MOSS + LoRA」来凑数，不如如实说明现状，把现阶段的 MOSS 当作「强裸底模直出引擎」来用。

---

## 实测数据汇总与选型建议

| 档位 | 代表模型 | 实测耗时 | 分辨率 | 场景 A 锐度 | 场景 B 锐度 | 一句话评价 |
| :--- | :--- | :-: | :-: | :-: | :-: | :--- |
| **MOSS 官方** | `moss_image_sft_int8_convrot` | 35–40s | 848×1488 | 3.46 | 1.69 | 中文理解稳、古风布料与氛围远超 Krea 2 官模 |
| **MOSS 最佳** | `Moss-PaxSinica_V3_int8_convrot` | 32–33s | 848×1488 | **4.16** | **2.73** | 裸模微纹理与写实厚重感拉满，不挂 LoRA 直接能打 |
| **Krea 2 官方** | `krea2_turbo_int8_convrot` | 30–33s | 1080×1920 | 1.39 | 1.12 | 裸跑偏淡偏软，但 8 步 2MP 速度极快、适合作为底座 |
| **Krea 2 裸模最佳** | `MuseByStableYogi v3.5` | 29–33s | 1080×1920 | 2.59 | 2.63 | 裸模肤质、雀斑与窗边通透光影极强，2MP 细节扎实 |
| **Krea 2 + LoRA 最佳** | `Kroma V7` + `CC风情万种-人像` | 32–33s | 1080×1920 | 1.88 | 2.00 | 综合最稳、零噪点、现代逆光与特写颜值天花板 |

*(注：锐度指标为全图高斯高通能量均值，受构图景深与背景虚化比例影响，仅作同架构/同场景辅助参考，最终判断仍以 1:1 原图肉眼观感为准。)*

最后按使用习惯给个简单结论：

- **不想折腾 LoRA、习惯用大段中文直接写意境和古风场景**：优先选 **MOSS-Image**（主推 `PaxSinica V3`、`dirtyMoss` 或走纪实路线的 `1111_hina_R4`），25 步直出就有极高的完成度，而且单个量化模型只要 5GB 左右，对硬盘很友好。
- **想要高分辨率（2MP）直出、极致现代逆光氛围，或者依赖人物/风格 LoRA 组合玩法**：优先选 **Krea 2**。裸跑首选 `Muse v3.5` 或 `Kroma V7`；挂 `CC风情万种-人像` 这类风格 LoRA 时，稳健选 `Kroma V7`，想要极致“去 AI 味”的真实感强烈推荐试试 `IntoRealismAsian`，权重控制在 `0.65–0.85` 之间基本不会翻车。
