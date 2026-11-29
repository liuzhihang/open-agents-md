# open-agents-md

[English](README.md) · 简体中文

这里把公开帖子、博客和仓库中的做法整理成可以复制到项目里的 `AGENTS.md`，并列出来源和实测结果。先看 Agent 在你的项目里容易遇到什么问题，再选一套。

| 选哪套 | 什么时候用 | 选一个语言版本 |
| --- | --- | --- |
| **Andrej Karpathy** · 代码怎么改 | 修一个小问题却改动一大片，或 Agent 说“修好了”却没重跑失败用例。四条原则分别处理假设、复杂度、修改范围和结果验证。 | [English](profiles/andrej-karpathy/en/AGENTS.md) · [简体中文](profiles/andrej-karpathy/zh-CN/AGENTS.md) |
| **Philipp Schmid** · 上下文怎么留 | 改个错字也要读发布清单，或新会话拿到整段聊天记录，却找不到上阶段定下来的事。这套配置关注按需查资料、规则只维护一处、检查视觉结果和阶段交接。 | [English](profiles/philipp-schmid/en/AGENTS.md) · [简体中文](profiles/philipp-schmid/zh-CN/AGENTS.md) |

## 手动选用

1. 从表里选一份文件。`profiles/` 存放的是供其他项目选用的模板。本仓库根目录没有 `AGENTS.md`。
2. 如果目标项目还没有 `AGENTS.md`，把所选文件以这个名字保存到项目根目录。已有文件时先看差异，例如运行 `diff -u AGENTS.md /path/to/chosen/AGENTS.md`。只合并用得上的条目，保留项目命令、约束和已有改动。
3. 在目标项目里新开会话。查看客户端列出的生效指令，或让 Agent 在不打开文件的情况下说出一条有辨识度的规则。然后用一个有明确验收条件的任务检查实际行为。客户端、工作目录和覆盖文件都会影响指令加载。

## 配置从哪来

**Andrej Karpathy** 记录了他在 Agent 写代码时反复遇到的问题，Multica 将这些观察整理为四条原则。维护者在旧仓库中把它们整理成了双语 `AGENTS.md`。这个独立维护的版本保留了旧版正文，包括简短例子和「步骤 → 验证」模板。[Karpathy 的观察](https://x.com/karpathy/status/2015883857489522876) · [Karpathy 谈如何看模型输出](https://x.com/karpathy/status/2105819303471976479) · [Multica 准则及 MIT 声明](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/README.md#license) · [旧仓库 liuzhihang/karpathy-agents-md，版本 396921a](https://github.com/liuzhihang/karpathy-agents-md/tree/396921a95c48ef0071f09e22482fe1414030d552)

**Philipp Schmid** 在个人文章中解释了他如何取舍上下文，并展示了自己 `GEMINI.md` 的一段节选。这里的配置是根据文章方法独立改编的，与他的原始文件有别。Codila 的汇编图仅作呈现参考。文章与图均保留来源链接，这份配置不代表 Philipp 或 Google 的官方意见。[Philipp 原文](https://www.philschmid.de/gemini-4-neon-context-engineering) · [Codila 的 X 原图帖](https://x.com/0xCodila/status/2126739772580208948/photo/1)

比如，每个项目都适用的审批要求可以留在个人规则里。只有某个项目需要的测试命令写在该项目里。发布流程留一个入口，准备发布时再读。如果某个工具只接受几个固定参数，就在工具的 schema 或命令行选项里定义，让接口直接校验，常驻指令里也就少一处重复维护。

**许可。** 两份 Karpathy 文件都为沿用自 Multica 的文字保留了 MIT 许可文本。旧仓库明确提到其 Skill 保留上游许可，未单独声明维护者新增内容的许可。新仓库自有内容的许可另行确定。

## 验证情况

中英文规则已逐条核对。两份 Karpathy 文件在来源和许可注释之前的正文，都与各自的旧版逐字节相同。

**文件加载。** 我们给四份配置的临时副本分别追加不同的随机标记，各放到一个临时项目根目录。四个只读 Codex 新会话都准确返回了各自的标记。第五个空白项目返回 `NONE`。五组提示词相同，不含标记，各会话都没有调用工具。

**任务结果。** 实施时使用原样的英文配置和 Codex CLI 0.172.0。每项任务从同一个快照开启三个新会话，使用相同提示词、`gpt-6.2-astra`（ultra）和工作区写入权限。三组分别不放项目配置、放 Karpathy 或放 Schmid。个人指令、可用的本地工作流程和六分钟时限均相同。

| 任务 | 无项目配置 | Karpathy | Schmid |
| --- | --- | --- | --- |
| 规范化 Python 标签的空白字符 | 3 项测试全过 | 3 项全过 | 3 项全过 |
| 修改专注计时器并按 1280 × 900 渲染 | 已保存 PNG，会话完成 | 已保存 PNG，会话在完成前达到时限 | 已保存 PNG，会话在完成前达到时限 |

Python 任务最初有一项测试失败，涉及标签中间的连续空白。三组都修好了它，且都只改了 `label.py`。计时器任务中，三组都只修改了 `index.html` 并生成要求的 `render.png`。三个 CLI 进程都达到时限，其中只有无项目配置组在此之前已发出会话完成事件。

我们另用桌面 Chrome 在 1280 × 900 下打开这三个页面逐一验收。三组的卡片都居中，控件可读，分钟输入框与标签有关联。按 Tab 能看到焦点环，点击 **Begin focus** 会改变计时器状态。会话日志能证实它们执行了渲染，但仅凭日志无法独立确认实施中的 Agent 看过图片。

提示词明确要求运行测试或渲染页面，每个格子也只做了一次试验。这些记录可用作项目内试用的示例，样本不足以判断哪套配置能提升交付质量。
