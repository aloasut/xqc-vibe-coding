# xQc 口头禅：swarm、cook，以及把 Agent 炒掉

源材料故意是混乱的。这份词汇表保留用词和玩笑，同时把三件事分开：xQc 本人、看上去像直播聊天或 TTS 的声音，以及工具实际证明做过的事。来自自动字幕的引语会标明，不当作权威的逐字转录。

他的原话保留英文，括号里是译文。

- **“Swarm it hard.”（使劲 Swarm。）** 在花园建造的简报里，xQc 要求做一道简单的围栏，说 “don't overcook,”（别做过头），并要求 “swarm it hard with the Opus agents.”（用 Opus agent 使劲 swarm）。这个组合既是玩笑，也是规格：一大堆 worker，一小段围栏。[编程剪辑，00:10:53](https://www.youtube.com/watch?v=atwowo-Nebg&t=653s)。
- **“Mega swarm.”（超级 swarm。）** 在 [01:19:25](https://www.youtube.com/watch?v=tYfRXRhD23I&t=4765s)，一行读起来像聊天或 TTS 的话说 “Ultra code unleashes the mega swarm.”（Ultra code 把 mega swarm 放出来了。）看上去像主播的回应是：早些时候试过，结果只是把事情弄慢了。这个说法可以留着；不要把它当成已核实的模型模式、有文档的触发词，或「一定会多出 worker」的保证。
- **“Cook mode”（Cook 模式）/ “sub-agents out the wazoo.”（子代理多到没边。）** 在 [Codex 交接片段](Transcripts/X-2131635631868825607.md) 的 00:10–00:32，他解释自己在 Claude 里的简称，说到把门徒召集起来、做完一整桌菜，并要求新助手照做。在 00:35–00:43，他用 “Don't speak when I'm speaking,”（我说话的时候别说话）打断，然后重述触发条件，问它听懂没有。这段片段展示的是口头交接，不是 worker 真的被派了出去。
- **“YOU'RE FIRED. FIRED. YOU'RE FIRED.”（你被炒了。炒了。你被炒了。）** 对着一座尺度不对的小镇作出反应时，xQc 演戏一样地把 AI 炒掉，并说他自己来做一份尺度参考。这是对这一轮戏剧化的否定，不是已核实的取消或删除。[小镇尺度，01:14:42](https://www.youtube.com/watch?v=atwowo-Nebg&t=4482s)。
- **“I'm going to fire it.”（我要把它炒了。）** 糟糕的光照也单独被假装炒了一次。编程剪辑和完整回放对同一时刻的时间偏移不同；不要把它们算成两起事件。[光照，03:21:11](https://www.youtube.com/watch?v=atwowo-Nebg&t=12071s) · [完整回放，05:30:46](https://www.twitch.tv/videos/2954257006?t=5h30m46s)。
- **“I heard you guys were on break.”（我听说你们在休息。）** 他训 “car guys,”（车组的人），说车和自行车已经做完了，把他们改派去做功能。这是把并行 worker 拟人化成一个制作组的例子。[车组，02:45:59](https://www.youtube.com/watch?v=atwowo-Nebg&t=9959s)。
- **“Make no mistakes.”（别出错。）** 他把它当作地图简报的收尾。听起来很决断，但并没有定义什么叫成功。在 00:49:49，它跟在具体指示后面：先把地图要素做出来，再检查它们。[地图简报，00:49:49](https://www.youtube.com/watch?v=tYfRXRhD23I&t=2989s)。

- **“Mega swarm” 不是 “more game instances.”（更多游戏实例。）** 在 [12 月 11 日 Kick 镜像，01:36:09](https://www.youtube.com/watch?v=yLdvRbVcCLs&t=5769s)，xQc 仍然要 swarm，但说游戏实例开得太多，并接受更慢的测试。这是 xQc 自己说出的约束，不是聊天那句 “ultra code”，也不能证明助手实际启动了什么。
- **“We're going cook mode.”（我们要进 cook mode 了。）** [12 月 11 日 Kick 镜像，06:47:20](https://www.youtube.com/watch?v=yLdvRbVcCLs&t=24440s) 与 [Twitch 回放，06:47:44](https://www.twitch.tv/videos/2956082200?t=6h47m44s) 里对得上的对白，说明更早那段交接片段就发生在这次直播里。Kick 字幕随后把回答标成另一个声音，看上去是助手；“Understood”（明白）仍然不能证明已经派发，也不能证明规则留了下来。
- **“You're fired. No, you're rehired.”（你被炒了。不，你又被雇回来了。）** 在 [12 月 11 日引擎声这一轮，04:32:32](https://www.youtube.com/watch?v=yLdvRbVcCLs&t=16352s)，xQc 马上把玩笑收回来，并要求再换一个声音。能执行的请求是改声音，不是删除、终止或回滚。

## 把这口气留下，但给它一件具体的事

*原创改编，不是引语：* “Hold it. You're fired **from this pass**. Keep the map; that lighting is cooked. Go back to the last good lighting and change only the streetlights. If I say mega swarm, split the independent checks, not the shared editor. Make no mistakes: show me the before and after from the same camera.”

「打住。你被炒掉的是**这一轮**。地图留着；那套光照做砸了。回到上一版好的光照，只改路灯。如果我说 mega swarm，拆开的是彼此独立的检查，不是共享的编辑器。别出错：用同一机位给我看改前和改后。」

在真正的 skill 里，**fired** 应当停下或改道当前工作，绝不表示删除文件或撤销无关改动。**Mega swarm** 应当是明确允许去考虑并行工作，而不是允许多花钱、绕过审批，或在 worker 没跑的时候声称它们跑了。
