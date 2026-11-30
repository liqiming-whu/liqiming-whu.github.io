---
title: "为什么我的 DSH 缓存命中率是 0%：把动态时间和环境信息请出 System Prompt"
date: 2026-12-01
categories: ["AI 工具"]
tags: ["DeepSeek Harness", "Prompt Cache", "造轮子"]
description: "开着环境上下文和人设控制台跑 DeepSeek Harness，缓存账本一拉全是 0%。排查发现秒级时间把系统提示前缀改成了每次必变的头部内容，关掉一个还会触发另一个的自动兜底。最后用 DSH 的 systemPrompt.context() 把两个插件改造成尾部快照，命中率回到 95%–99%。"
cover: /assets/img/bg6.jpg
---

前几天拉了一下 DeepSeek Harness（下面简称 DSH）的缓存账本，差点没看明白上面那行数字：一整个长对话跑了一百多轮，总输入一千多万 token，**缓存命中率：0%**。

每一轮都在老老实实全额计费。再往下翻归因记录，报错栏清一色写着同一行话：`host rewrote system prompt`、`head <1KiB`。一百五十次请求里，次次都是头部那几百字节变了样，导致整条十几万 token 的前缀缓存从第一个字节起全部作废，累计白白重计费了一千四百多万 token。

系统提示里明明没去手动改配置，怎么会每一步都在变？顺着日志一路往下翻，翻出了之前自己写插件时埋下的连环坑。

## 第一颗雷：写进系统提示的秒级时钟

先查的是 [dsh-environment-context](https://github.com/liqiming-whu/dsh-environment-context)。这个插件的用途和之前在 [Operit](/posts/operit-environment-context-injector/) 上写的一样：让模型知道现在几点、外面什么天气、电脑还剩多少电。

问题出在它早期（v0.4.x）注册这段信息的方式：

```ts
ctx.systemPrompt.section({
  name: 'environment-context',
  order: entry.sectionOrder,
  interpolate: false,
  text: () => formatEnvironment(snapshot, readSettings(entry)),
})
```

DSH 在每次向模型发请求前组装输入，都会调一遍所有 `section()` 的 `text` 回调，拼进 **System Prompt** 的最前面。而 `formatEnvironment()` 里第一行就是精确到秒的当前时间：

```text
【现实环境信息】
当前时间：2026年11月30日 13:52:47
时区：Asia/Shanghai
...
```

这意味着每隔几秒模型多走一步工具调用，System Prompt 头部的这串数字就跳一次。对大模型服务端的前缀缓存（Prompt Cache）来说，前缀只要有一个 token 对不上，后面整段上下文就得从头算一遍——**秒级时间放在系统提示里，等价于把前缀缓存彻底废掉**。

不仅如此，里面还顺带塞着每 30 分钟刷新的天气、插拔电源时会跳动的电量百分比，全都是不定时爆破前缀的隐患。

## 第二颗雷：关掉一个，另一个自动补位

定位到这里，我先把环境插件设置里的「注入时间」关掉，验证接口确认返回的提示词里已经没有 `当前时间` 这一行了，然后满怀期待地跑了一轮复测。

结果账本拉出来：**还是 0%**。

没办法，只能用 Node 的 `zlib.zstdDecompressSync` 把 DSH 落盘的 `session.v4.jsonl.zstd` 直接解开看发出去的原始系统消息。翻到最后几轮一看，系统提示里居然还躺着一段结构极其眼熟的文本：

```text
【现实环境信息】
当前时间：2026年11月30日 13:44:19
时区：Asia/Shanghai (UTC+08:00)
星期：星期一
```

我瞬间想起来了——这是 [DSH 人设控制台（dsh-persona-hub）](/posts/dsh-persona-hub/) 干的好事。

之前写人设控制台的时候，为了不硬依赖环境上下文插件，我专门做了一个每 10 秒轮询 `/api/environment-context/snapshot` 的 `persona-hub-time` 兜底逻辑：一旦检测到环境插件没装、停用，或者**把时间注入关掉了**，人设控制台就会立刻主动接管，自己往系统提示里补上一份带秒的时间块。

本来是怕丢了时间的贴心设计，结果在这里成了精准补刀：左边刚把秒级时间关掉，右边十秒钟后无缝顶上，系统提示继续每一步都在头部变脸。

把人设控制台的兜底模式切到 `off` 之后，下一条请求的缓存命中率立刻从 `0.0%` 跳到了 **95.3%** 和 **95.8%**。为了确认不是错觉，我又把环境插件的时间重新打开测了一次——下一条请求当场跌回 `0.0%`。原因到这一步彻底实锤，没有任何玄学。

## 治本：从 `section()` 搬到 `context()`

搞清楚原因后，问题变成了怎么两全：总不能为了保住缓存，让模型重新活在不知道今夕何夕的真空里。

翻了一下 DSH 的 `@deepseek-ai/dsh-system-prompt` 类型定义和文档，发现其实官方早就把「静态提示词」和「动态上下文」拆成了两个完全不同的注册入口：

- **`ctx.systemPrompt.section()`**：拼接到 System Prompt 正文里，适合人设、规则、约束这类整个会话基本不动的内容。
- **`ctx.systemPrompt.context()`**：注册为有序的动态运行时上下文（`PromptContext`）。在模型循环里，它**不会去改写 System Prompt**，而是作为一条带 `source.form = "snapshot"` 标记的 `user` 角色消息，**追加在对话历史的尾部**。

也就是说，DSH 自己的时间上下文（`time-context`）本来就是走这条路追加在消息尾巴上的。只要把动态信息从 `section()` 挪到 `context()`，无论时间每秒怎么跳、天气半小时怎么变，改变的永远只有整包请求的最后几百个字节，前面的系统提示和几十万 token 的历史对话一个字节都不会动。

改造本身非常克制，两个插件各改一行核心注册逻辑：

- **[dsh-environment-context](https://github.com/liqiming-whu/dsh-environment-context)（v0.4.1 → v0.5.0）**：把 `ctx.systemPrompt.section(...)` 改成 `ctx.systemPrompt.context(...)`，继续沿用原有的 `sectionOrder`（默认 20）和 `interpolate: false`，保证旧的配置文件不用改动。
- **[dsh-persona-hub](https://github.com/liqiming-whu/dsh-persona-hub)（v1.7.3 → v1.8.0）**：人设主规则 `persona-hub` 不包含秒级时钟，留在 `section()` 里；把随时间跳动的兜底注入 `persona-hub-time`（默认 `order: 19`）同样改成 `ctx.systemPrompt.context(...)`。

## 改完之后的数据

把新版本打包安装进 profile 并重启实测后，从日志和缓存账本两头都能直接看到变化：

1. **System Prompt 彻底干净了**：拆开最后一次发送的系统消息，`【现实环境信息】` 和秒级时间已经完全消失，系统提示的字节长度不再随着时间跳动。
2. **环境信息照样实时更新**：每一步模型请求的尾部都会跟上一条最新的运行时上下文快照，时间、天气、电量全部正常生效。
3. **缓存命中回到正常水平**：优化落地后，排除压缩折叠等正常重排操作，日常单轮请求的缓存命中率稳定在 **95%–99%**。重启 DSH 后的第一次请求（`#161`）就直接打出了 **98.7%** 的命中率，重启交接本身只重计了 54 token。

| 阶段 | 时间 / 环境注入方式 | 实测缓存命中率 | 原因 |
| :--- | :--- | :--- | :--- |
| 修复前 | 塞在 `systemPrompt.section()` | 0.0% | 秒级时间每步改写 System Prompt 头部 |
| 只关环境插件时间 | `dsh-persona-hub` 10 秒后兜底接管 | 0.0% | 兜底块同样写在 `section()` 里 |
| 两边全关时间 | 无实时时间块 | 95.3%–95.8% | 前缀稳定，但模型丢失时间与环境感知 |
| **升级后** | **`systemPrompt.context()` 尾部快照** | **95%–99%** | **变化只落在对话尾部，前缀字节级稳定** |

两个插件的新版都已经打包发了 Release：

- [dsh-environment-context v0.5.0](https://github.com/liqiming-whu/dsh-environment-context/releases/tag/v0.5.0)
- [dsh-persona-hub v1.8.0](https://github.com/liqiming-whu/dsh-persona-hub/releases/tag/v1.8.0)

如果你也在给 DSH 写插件，只要注入的内容里有时间戳、实时状态、或者任何每轮会变的字段，**别往 `systemPrompt.section()` 里塞**，直接走 `systemPrompt.context()` 挂在尾部就好。省下的不只是账单上的 token，还有每轮等待重新预填充的时间。
