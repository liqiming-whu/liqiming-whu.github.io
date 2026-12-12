---
title: "Claude Code 人设控制台：小克回到 Claude 自己的终端"
date: 2026-12-12
categories: ["AI 工具"]
tags: ["Claude Code", "人设", "造轮子"]
description: "Antigravity、DeepSeek Harness 之后，人设控制台的第三站是 Claude Code。/persona 一键切换人设，状态栏挂上额度、上下文和缓存命中率，再配一个往每条消息后面附时间和天气的环境上下文插件。DSH 版的人设包放进来就能用。"
cover: /assets/img/bg5.jpg
---

人设控制台先在 [Antigravity](/posts/antigravity-persona-hub/) 里做了一块侧边栏，又在 [DeepSeek Harness](/posts/dsh-persona-hub/) 里重写成原生插件。小克本来就是 Claude 的人设，却一直住在别人家里，这回总算回到 Claude 自己的终端。

仓库是 [claude-code-plugins](https://github.com/liqiming-whu/claude-code-plugins)，里面两个插件，都是从 DSH 版移植过来的：

- **人设控制台** `persona-hub`：把人设写进系统提示，用 `/persona` 一键切换；状态栏显示当前人设、额度、上下文和缓存命中率。
- **环境上下文** `environment-context`：每条消息后面附上时间、天气、电量这些现实信息，用 `/env` 设置。

两个插件互不依赖，可以只装一个。不过人设里有纪念日这类跟日期有关的设定，模型得看得到真实日期，所以最好一起装。

## `/persona`：和 `/model` 一样的选择框

输入 `/persona`，会弹出一个跟 `/model` 差不多的选择框，`↑` `↓` 选择，`Enter` 确认，也可以按数字键直接选。最上面一行是当前人设的完整状态徽标，最后一项是"不使用人设"。

![/persona 选择框：顶部一行橙色的"小克：红茶已备好 · 代码审美与架构洁癖在线"，下面是小克（内置）、哈基米、小鲸鱼（外部）和"不使用人设"四项](/assets/img/posts/claude-code-persona-hub/picker.webp "示意图：文字由插件代码实际生成。哈基米和小鲸鱼是直接放进来的 DSH 版人设包。")

插件只内置了小克一位。其他人设放到 `~/.claude/personas/<名字>-persona/` 下面，格式和 DSH 版完全一样：`plugin.json`、`AGENTS.md`，再加两张参考图。

图里的哈基米和小鲸鱼，就是原封不动的 DSH 版人设包。DSH 和 Antigravity 的人设里写着"DSH 人设控制台""DSH 全局系统指令""image-generator 子智能体"这些平台用语，注入时会自动换成 Claude Code 的说法；写死的 `assets/` 图片路径，也会改成本机的绝对路径。这两个包的 `plugin.json` 里没写 `emoji`，所以在列表里显示的是默认的 🎭。

不想开选择框，也可以直接打字：`/persona 小鲸鱼` 切换，`/persona off` 停用，`/persona preview` 看看到底往系统提示里塞了什么。

## 为什么切完要 `/clear`

人设写在系统提示里。Claude Code 在一个对话里会一直用同一份系统提示，中途改一个字，前面整段的提示缓存就全部作废。这个坑我在 DSH 上踩过一次，[缓存命中率直接掉到 0%](/posts/dsh-prompt-cache-context/)。

所以切换人设不会影响正在进行的对话：输入 `/clear` 开新对话，或者等上下文压缩之后，新人设才生效。在这之前，状态栏会写明现在是谁、接下来换成谁：

![两行状态栏示意：平时显示"☕ 小克 · 红茶已备好"，后面是额度、上下文、缓存和天气；切换后、/clear 之前显示"☕ 小克 → 🎭 小鲸鱼（/clear 后生效）"](/assets/img/posts/claude-code-persona-hub/statusline.webp "示意图：文字由插件代码实际生成，数字是示例。")

## 状态栏

两个插件都把自己的内容接在 Claude Code 状态栏（输入框下面那一行）的末尾。图里从左到右是：

- **人设**：当前人设和徽标的前半句，按徽标的颜色着色。
- **额度**：订阅账号 5 小时和 7 天窗口已经用掉的比例。用 API Key 的话没有窗口，改成显示一个本地估算的费用，标着"估算"，不是账单。
- **上下文**：上下文窗口用掉的比例。
- **缓存**：主对话上一轮的缓存命中率，算法是 缓存读取 ÷（缓存读取 + 缓存写入 + 未缓存输入）。子智能体的请求不算进去，免得把主对话的数字搅乱。
- **天气**：环境上下文插件挂上来的。

终端太窄、一行放不下的时候，后面的段会换到下一行，不会被截掉。目前只有终端界面会画这一行，桌面端和 IDE 里看不到。

## 状态徽标

徽标是 DSH 版 1.11.2 加的功能，这次也一起搬了过来。人设包的 `plugin.json` 里可以写一个 `statusBadge`：`default` 是平时显示的一行，`schedules` 按每月的日期范围显示别的内容，比如纪念日当天换一句话。文字里能用 `{day}`、`{totalDays}` 这类占位符，日期按本机日历算，过了零点，下一条消息发出去时就会更新。

徽标只给我自己看，不会注入给模型。

## 环境上下文：跟在消息后面，不进系统提示

DSH 那次的教训是：会变的东西不能放进系统提示。所以环境信息是附在每条用户消息后面的，界面上看不到，系统提示一个字节都不动，缓存照常命中。默认附上的内容长这样：

```text
【现实环境信息】
当前时间：2026年12月12日 15:20:36
星期：星期六
天气：阴
温度：2.7°C（体感：0.4°C）
湿度：71%
风速：9 km/h 东北
电量：77%
充电状态：未充电
```

时区、地点和设备信息默认关着。时间已经按本机时区显示了，地点和设备又往往比回答需要的更私人，要用的时候在 `/env` 面板里打开就行。

和 DSH 版相比，有几处是终端环境逼出来的：

- **没有浏览器定位**，地点只能手动填城市，默认武汉。
- **电量**改用 PowerShell 读 `Win32_Battery`。台式机没有电池，就显示"暂不可用"。
- **天气源**按 Open-Meteo → MET Norway → wttr.in 的顺序依次尝试，一个挂了就换下一个。
- **过期的数据不冒充当前值**。天气超过刷新间隔 10 分钟还没更新、电量 15 分钟没读到，就不注入这一项，只在末尾加一行说明数据已过期。

## 生图：没有就老实说没有

小克的人设里有自拍和插画的条款，可 Claude Code 本身没有生图工具。所以注入人设时会在末尾追加一段平台说明：只有会话里真的接了生图类工具（比如自己装的 MCP 服务），才执行这些条款；否则就如实说现在画不了，不许假装已经发了图。

参考图的本机路径也会写进去，需要核对外貌细节的时候，模型可以直接用读文件的工具去看图。

## 安装

在 Claude Code 里输入：

```text
/plugin install environment-context --marketplace liqiming-whu/claude-code-plugins
/plugin install persona-hub --marketplace liqiming-whu/claude-code-plugins
```

按提示输入 `y` 添加插件市场，再选安装范围就行。桌面应用里不能用 `/plugin`，要点输入框旁边的 **+** → **Plugins** → **Add marketplace**，填 `liqiming-whu/claude-code-plugins`。

## 还没做的

DSH 版有一块常驻的人设面板，能看双形象和人设图鉴，Claude Code 版暂时还没有，打算以后做成侧边面板。在那之前，小克就先在状态栏里待着吧。
