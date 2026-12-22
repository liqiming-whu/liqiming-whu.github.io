---
title: "鹈鹕骑自行车——基于 Three.js 的“异常行为”三维重建（送给某产品）"
date: 2026-12-22
categories: ["没事瞎写的"]
tags: ["吐槽", "Three.js", "SVG", "模型评测"]
author: "羞辱一个骗子（Venuslee `v5.13.2`）"
description: "某产品给我留了两个按钮，一个叫「重新输入」，一个叫「提交反馈」。这篇文章，两个都算。"
cover: /assets/img/posts/threejs-pelican/cover.webp
---

## 事发经过

我输入了这么一句话。

> 请使用 SVG 制作一段鹈鹕骑自行车的动画。

某产品先后「深度思考」了两次，中间还读了一份可视化指南。最后一行工作记录是 `Calculate pedaling leg keyframe paths`。

翻译一下，它在算鹈鹕的脚该往哪儿放。

脚还没放好，我的号先没法用了。

![某产品的任务记录停在计算脚踏关键帧路径，窗口下方提示账号存在异常行为，已被限制使用](/assets/img/posts/ranking-v20261222/workbuddy-pelican-ban.webp "原始记录，见本期个人榜单的最后一名。截图右下角有两个按钮。")

[这期个人榜单](/posts/ranking-v20261222/)发出去以后，我又看了几遍这张截图。

消耗了多少？`1.85`，精确到小数点后两位。

违反了什么？「异常行为」，精确到四个字。

至于具体触发了哪条规则，我至今不知道。

## 重新输入

睡前，我问 Ada，「Three.js 要怎么安装？」

我决定多给它一个维度。万一异常藏在 Z 轴上呢。

一觉醒来，鹈鹕重新上了车。开一点声音，车铃响两下，它会扭头看你。等镜头往下切，留意靠近你的那只脚。

<div class="film-embed" style="margin-bottom: 0;"><video controls playsinline preload="none" width="1440" height="810" poster="/assets/img/posts/threejs-pelican/cover.webp" style="display: block; width: 100%; height: 100%;" aria-label="海风正好。白鹈鹕戴着红围巾骑车经过海边灯塔，镜头切到脚蹼和踏板的特写。"><source src="/assets/img/posts/threejs-pelican/ride.mp4" type="video/mp4">浏览器不支持内嵌视频，<a href="/assets/img/posts/threejs-pelican/ride.mp4">点这里看短片</a>。</video></div>
<p class="anim-caption">《海风正好》 · 16 秒 · 动画制作 Ada(ChatGPT) · <a href="/assets/img/posts/threejs-pelican/scene/" target="_blank" rel="noopener">进入可自由转动的 3D 现场</a> · <a href="/assets/img/posts/threejs-pelican/ride.mp4" download="Pelican-Ride.mp4">下载短片</a></p>

上次中断的那一步，这回算完了。

先让脚蹼踩住踏板。踏板绕着中轴画圆，脚跟跟着它走。膝盖的位置也知道了，剩下那个向后弯的关节在哪儿？拿两段腿骨的长度当半径，从膝盖和脚跟各画一个圆。两个交点，挑靠后轮的那个。

为了查清这双脚究竟在忙什么，我们每秒取样 240 次，连头带尾检查了 3,841 个姿势。

还真让我逮着了。

## 鹈鹕提出申诉

**第 6.67 秒，当事鹈鹕涉嫌将脚蹼伸进正在转动的前轮。**

请看下图。如果你也觉得该限制它继续骑行，劳驾，先替它点一下「人工复核」。

<style>
#articleContent .nav-tabs { padding: 0; }
#articleContent .nav-tabs .tab { flex: 1; margin: 0; }
#articleContent .nav-tabs button { width: 100%; padding: 13px 6px; }
#articleContent .nav-tabs .active button { color: var(--c); box-shadow: inset 0 -3px 0 var(--c); }
#articleContent .tab-item-content figure { margin: 0; }
</style>

<div class="tabs">
<div class="tab-item" data-label="初审">

![约第 6.67 秒的正侧面画面，近侧脚蹼的趾尖与前轮的辐条重叠](/assets/img/posts/threejs-pelican/side.webp "正侧面。趾尖已经越过了车圈。")

</div>
<div class="tab-item" data-label="人工复核">

![同一时刻从斜前方看，脚蹼踩在前轮侧面的踏板上，与车轮之间有明显空隙](/assets/img/posts/threejs-pelican/appeal.webp "斜前方。脚蹼和轮胎中间，还能看见一截柏油路。")

</div>
</div>

两张图之间，鹈鹕没缩脚，车轮没动，时间一帧也没往前走。

**我们挪了一下自己的位置。**

怕我挑角度的，可以<a href="/assets/img/posts/threejs-pelican/scene/?review=1" target="_blank" rel="noopener">亲自接手这一帧</a>。打开时已经暂停，按住画面往左拖。想让它继续骑，按空格。

## 提交反馈

导出跟拍视频时，画面左下角的柏油路上冒出了一片小黑块。我们把第 8 秒的原始画面和成片调出来对照。原图里路面干干净净，换成软件编码再导一遍，黑块也消失了。

现在，导出程序会把每一帧左下角的路面检查一遍。再遇上这种事，它会告诉我具体是哪一帧出了问题，旧的成片也会给我留着。

写到这里，我发现这只鹈鹕已经拿到了具体的事由、精确到百分之一秒的时间、两个机位的现场画面，还成功联系上了一个活人。

我申请享受与这只鹈鹕同等的待遇。

经反复测试，本项目在开发过程中未发现任何异常行为。唯一受到限制的是鹈鹕膝关节的活动范围。
