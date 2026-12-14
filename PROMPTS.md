# 受 xQc 启发的 vibe coding 提示词

这些是原创、可复用的提示词，改编自 [PLAYBOOK](PLAYBOOK.md) 里那些能用的模式。它们不是找回的私有提示词，也不是逐字引语。请换成你自己的资源和目标来用。

每一条都先给中文版，再保留英文原文。

## 1. 开始一个垂直切片

**中文**

```text
好，这款游戏是这样：[一句话]。手感上参考 [参考作品] 的 [要借的具体感觉]，不要做成克隆。玩家从 [状态] 开始，做 [动作]，得到 [结果]，再用这个结果去 [下一个动作]。

但这一轮，锁定 [一个切片]。别动 [范围外的系统]。占位资源就可以。我应该能够 [三个可观察的步骤]，并看到 [具体结果]。

先看已经有的东西。然后做出最小能跑的版本，并跑通上面这个流程。告诉我你改了什么，以及你实际确认了什么。如果你跑不了，给出精确的复现步骤，并说明它还没测过。
```

**英文原文**

```text
Okay, here's the game: [one sentence]. Think [reference] for [specific feel], not a clone. The player starts at [state], does [action], gets [result], then uses that result to [next action].

But for this pass, lock in on [one slice]. Leave [out-of-scope systems] alone. Placeholder assets are fine. I should be able to [three observable steps] and see [specific result].

Inspect what's already there. Then build the smallest working version and run that exact flow. Tell me what you changed and what you actually confirmed. If you can't run it, give me the precise repro steps and say it's untested.
```

## 2. 照着截图做地图白盒

**中文**

```text
看我们正在用的这张草图。[颜色 A] 表示 [区域]；[颜色 B] 表示 [区域]；[标记] 是 [出生点/入口]。[路线] 把 [A] 连到 [B]。先把尺度、地标和通行做对。保持 [已有的特定路线/出生点] 不动。先不要装饰资源、任务或经济系统。

我应该能够在 [起点] 出生，大约 [时间] 内到达 [目的地]，并且不看 UI 也知道往哪走。在编辑器里测这个，记下实际通行时间。白盒做完就停。
```

**英文原文**

```text
Look at the sketch we're working from. [Color A] means [zone]; [color B] means [zone]; [marker] is [spawn/entrance]. [Route] connects [A] to [B]. First get the scale, landmarks, and traversal right. Keep [specific existing routes/spawn] intact. No decorative assets, quests, or economy yet.

I should be able to spawn at [start], reach [destination] in about [time], and tell where to go with no UI. Test that in the editor and note the actual travel time. Stop after the blockout.
```

## 3. 把一次试玩抱怨变成修复

**中文**

```text
等一下。在 [模式] 里，我在 [位置] 出生，然后做 [步骤]。现在的结果是 [实际结果]。我要的是 [期望结果]。把 [应该保持不变的部分] 当成已经定死的。这一轮不要新功能。

先复现，再修掉能解释这个问题的最小那一处，然后用同一个测试再跑一遍。如果涉及两名玩家，用两个客户端验证，并报告每个客户端看到了什么。写上改过的文件，以及任何还没测的情况。
```

**英文原文**

```text
Hold up. In [mode], I spawn at [location] and do [steps]. It currently [actual result]. I want [expected result]. Treat [what should stay the same] as fixed. No new features in this pass.

Reproduce it, fix the smallest thing that explains it, and run the same test again. If this involves two players, verify it with two clients and report what each client sees. Include files changed and any untested cases.
```

## 4. 把做过了头的一轮收回来

**中文**

```text
做过了。保留 [具体行为或组件]。只回退或关掉上一轮不想要的添加：[列表]。别动无关的修改。先给我 [切片] 的朴素版本，好让我们在没有那些附加物的情况下判断 [尺度/手感/循环]。然后停下，告诉我现在什么还能用。
```

**英文原文**

```text
It went too far. Keep [specific behavior or component]. Revert or disable only the unwanted additions from the last pass: [list]. Don't touch unrelated edits. Give me the plain version of [slice] first so we can judge [scale/feel/loop] without the extras. Then stop and show what still works.
```

## 5. 拆开一轮更大的构建，又不要踩到已有修改

**中文**

```text
这一轮由你来协调。先锁住共享接口：[输入、输出、共享路径]。只有在编辑边界不重叠时，才把 [任务 A] 和 [任务 B] 交给不同的 worker。[集成负责人] 拥有共享文件。目标是 [可玩的验收检查]，不是一捆互不相干的功能。如果任务没法干净地拆开，就串行做。除非我明确批准，否则不要发布、不要花钱、不要安装新依赖，也不要放宽权限。把合并测试的结果带给我，然后停下。

编程 worker 和正在运行的游戏实例分开设上限：[worker 上限] 和 [测试客户端上限]。复用空闲的测试客户端。如果机器到顶了，编辑器检查按顺序跑；不要因为我说了 swarm 就再开更多实例。
```

**英文原文**

```text
You're coordinating this pass. Lock the shared interface first: [inputs, outputs, shared paths]. Give [task A] and [task B] to separate workers only if their edit boundaries don't overlap. [Integrator] owns shared files. Work toward [playable acceptance check], not a bundle of disconnected features. If the tasks can't be separated cleanly, do them serially. Don't publish, spend money, install new dependencies, or broaden permissions unless I specifically approve it. Bring me the combined test result and stop.

Keep coding workers and running game instances under separate caps: [worker limit] and [test-client limit]. Reuse idle test clients. If the machine hits the limit, run editor checks in sequence; don't spin up more instances just because I said swarm.
```

## 6. 把一条简称命令搬到另一个编程助手

改编自 [转录](Transcripts/X-2131635631868825607.md) 里的口头交接，不是一条找回的提示词。

**中文**

```text
当我说 “swarm this” 时，我的意思是：把这个任务拆成彼此独立的部分，只委派那些可以分开做、分开检查的部分。先告诉我有哪些部分、每一部分谁负责、谁来集成。如果没法委派，或者这些任务共用一个编辑器或同一批文件，就直接说出来，然后串行做。保持现有的审批和花费上限。现在先确认这条规则；在我给你任务之前不要开始干活。第一次真跑的时候，报告哪些 worker 实际跑了，以及合并检查验证了什么。
```

**英文原文**

```text
When I say “swarm this,” I mean: split this task into independent pieces and delegate only the pieces that can be worked on and checked separately. First tell me the pieces, who owns each, and who integrates them. If delegation is unavailable or the tasks share an editor or files, say so and work serially. Keep the existing approval and spending limits. Acknowledge the rule now; don’t start work until I give you a task. On the first real run, report which workers actually ran and what the combined check verified.
```

## 7. 留住这些 xQc 口头禅

说法和出处见 [词汇表](XQC-ISMS.md)，那里还有一条原创的、假装解雇的提示词。

## 短跟进公式

**中文**

> 我做了 **[步骤]**。它变成了 **[实际]**。我要的是 **[期望]**。保留 **[不变量]**。只修 **[切片]**。把 **[证据]** 亮出来。

**英文原文**

> I did **[steps]**. It did **[actual]**. I wanted **[expected]**. Keep **[invariant]**. Fix only **[slice]**. Show **[proof]**.
