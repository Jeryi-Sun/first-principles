# 第一性原理 · First Principles

一个能陪你推敲问题的中文 Codex Skill。遇到卡点时，先找出自己把哪条假设当成了事实，再设计一个能让自己改变主意的小验证。

> 给 AI 加上检索，同样 100 道题，前后都答对 80 道。可以删掉检索了吗？

先把两次结果按题号对齐。下面是两个**假想例子**，每行对应同一批 100 题。

| 可能的情况 | 两次都对 | 错变对 | 对变错 | 两次都错 | 答对数 |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 80 | 0 | 0 | 20 | 80 → 80 |
| B | 70 | 10 | 10 | 10 | 80 → 80 |

总分只告诉我们净变化为零。A 中每道题的对错都没变，B 中有 20 道题的对错变了。要判断是否保留检索，先看看哪些题受益、哪些题受损，再排查随机波动和额外成本。光凭这张表还无法判定原因。

## 安装

把下面这句话发给 Codex 即可。仓库根目录就是技能目录。

```text
请用 $skill-installer 从 GitHub 仓库 Jeryi-Sun/first-principles 安装技能，路径为 .，技能名为 first-principles。
```

也可以在 macOS 或 Linux 终端执行以下命令，二选一即可。

```sh
git clone https://github.com/Jeryi-Sun/first-principles.git "$HOME/.agents/skills/first-principles"
```

安装后在 Codex 中输入 `$first-principles`。如果列表尚未更新，重启 Codex 再试。详见 [Codex 技能使用说明](https://developers.openai.com/codex/skills/)。

## 试着问一次

**直接分析**　需要一个判断和下一步时，给出你掌握的信息和限制。

```text
$first-principles 同一批题，加检索前后都答对 80/100。我只有半天时间，先做什么检查最能帮我决定是否保留检索？
```

**陪我想**　想自己得出答案时，让它每次只问一个问题。

```text
$first-principles 我总觉得还要再读 50 篇论文才能定选题。陪我想，先别给结论，每次只问一个问题。
```

**一页纸练习**　想摆脱现成做法时，先把目标和手段分开。

```text
$first-principles 我想让每周组会更有用。用一页纸分清事实、假设和约束，给出三种做法，以及最省事的验证办法。
```

## 来源与改编

- **思考练习**来自 BookNote（@BookNoteApp）的 [How to Use First Principles Thinking to Solve Any Problem](https://x.com/BookNoteApp/status/2132830542512943392)。第 3 节区分事实与假设，第 6 节区分目标与手段，第 11 节讨论小规模验证，第 16、17 节是纸笔练习和检验假设的五个问题。
- **对话方式与应用**由本项目设计。逐轮追问、检索案例和表中数字用于演示，没有引用实验数据。Skill 的完整指令见 [SKILL.md](SKILL.md)。
- **延伸阅读**　John R. Platt 在 [Strong Inference](https://doi.org/10.1126/science.146.3642.347)（*Science* 146, 347–353, 1964）中讨论如何提出相互竞争的解释，再设计能区分它们的实验。这给“下一步验证什么”提供了一条思路。

欢迎下载并在自己的 Codex 中使用。技能只含文字指令与界面配置，无需额外脚本、API 密钥或原文 PDF。
