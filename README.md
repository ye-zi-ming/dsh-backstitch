<div align="center">

<picture><source media="(max-width: 600px)" srcset="assets/cover-zh-small.png">![回形针 · dsh-backstitch — 模型在升级，你也一起进步吧！](assets/cover-zh.png)</picture>

</div>

<div align="center">

[v0.1.5](https://github.com/ye-zi-ming/dsh-backstitch/releases/tag/v0.1.5) · [在线安装](https://github.com/ye-zi-ming/dsh-backstitch#install) · [成长曲线](https://github.com/ye-zi-ming/dsh-backstitch#growth) · [完整功能](https://github.com/ye-zi-ming/dsh-backstitch#features) · [English](README.en.md)

</div>

**上个月要解释三遍的事，这个月能不能一句话说清？**

回形针是 DeepSeek Harness（DSH）里的 AI 协作教练。它帮你看懂 AI 可能怎样理解你的话，给出一句可以直接用的改写。用成长曲线回看你怎么提问、拆任务和纠偏，再用验收记录看看哪些做法真的省下了返工。

<a name="install"></a>

**v0.1.5 新增**　发送前点 **增强**，同一次请求就能看到原稿分数和改写建议。直接采用后，回形针沿用原稿评分，省去一次复盘请求。[看看怎么用](https://github.com/ye-zi-ming/dsh-backstitch#mode)

## 在线安装

**macOS 和 Windows 都用这个地址。** 在 DSH 桌面版打开 **插件 → 添加插件**，复制下面一整行，粘贴到 **包名或地址**，点 **安装 → 立即启用**。

```text
https://github.com/ye-zi-ming/dsh-backstitch/releases/latest/download/dsh-backstitch.tgz
```

装好后，在任意一轮回答的复制、点赞按钮旁点 **帮帮我**，就能体验第一次复盘。也可以在 [DSH 插件市场](https://awesome-dsh-plugin.com/zh/p/ye-zi-ming/dsh-backstitch/) 搜索 `dsh-backstitch`。市场同步期间，以上地址直接安装 GitHub 最新正式版。

<details>
<summary><strong>DSH Web 在线安装</strong> · Windows PowerShell、macOS 和 Linux</summary>

使用 **DSH Web** 时，在运行服务的电脑上打开终端，按系统执行一条命令。

**Windows PowerShell**

```powershell
dsh.cmd plugin --profile web add https://github.com/ye-zi-ming/dsh-backstitch/releases/latest/download/dsh-backstitch.tgz
```

**macOS / Linux**

```sh
dsh plugin --profile web add https://github.com/ye-zi-ming/dsh-backstitch/releases/latest/download/dsh-backstitch.tgz
```

用 `web` 配置重启 DSH 服务，再刷新页面。桌面版和 Web 版分别安装，分别保存记录。桌面版自带运行环境。插件兼容 DSH `^0.3.0-rc.2`、Node.js `^22.19.0 || >=24.0.0`。

</details>

**需要离线安装？** 下载对应的 v0.1.5 安装包。

<div align="center">

[![下载 macOS 插件包 (.tgz)](assets/mac.svg)](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.5/dsh-backstitch-0.1.5.tgz) [![下载 Windows 离线包 (.zip)](assets/windows.svg)](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.5/dsh-backstitch-0.1.5-Windows.zip)

</div>

<details>
<summary>离线安装步骤、版本升级和文件校验</summary>

| 系统 | 下载后怎么做 |
| --- | --- |
| [macOS · 下载插件包](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.5/dsh-backstitch-0.1.5.tgz) | 保留 `.tgz` 文件。在 Finder 选中文件，按 `⌥⌘C` 复制完整路径。 |
| [Windows · 下载离线包](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.5/dsh-backstitch-0.1.5-Windows.zip) | 右键选「全部解压」，打开 `START.html`，点 **复制安装地址**。保留里面的 `.tgz`。 |

将地址粘贴到 **插件 → 添加插件 → 包名或地址**，点 **安装 → 立即启用**。Windows 手动复制路径时，去掉两端的双引号。Mac 浏览器若自动解压了文件，可以直接用上面的在线地址。

Web 版离线安装时，进入存放 `.tgz` 的目录，按系统执行一条命令。

```powershell
dsh.cmd plugin --profile web add ("file:" + (Resolve-Path -LiteralPath ".\dsh-backstitch-0.1.5.tgz" -ErrorAction Stop).Path.Replace('\','/'))
```

```sh
dsh plugin --profile web add "file:$PWD/dsh-backstitch-0.1.5.tgz"
```

升级前先完成手头的任务。市场显示 **更新** 时可以直接更新。通过链接或本地包安装的插件，若 DSH 提示已安装，按提示先卸载旧插件再添加新版。升级后完全退出并重开 DSH，macOS 可按 `⌘Q`，Windows 可从系统托盘退出。回形针的本地记录独立存放。

[下载 SHA-256 校验值](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.5/SHA256SUMS) · [全部发行文件](https://github.com/ye-zi-ming/dsh-backstitch/releases/tag/v0.1.5)

</details>

<a name="growth"></a>

## 看见自己怎么进步

打开 **设置 → 回形针 → 学习进步**。想看自己说话有没有更准确，就选 **表达**，固定同一个评分模型，再切换 **周、月、年**。也可以选总分或其他七项能力。

<div align="center">

![演示数据，表达分项的 12 周趋势，48 条记录，平均 71.2 分。](assets/progress-zh.png)

</div>

*这是 48 条模拟记录，每周 4 条。下文截图也使用演示数据。*

图中「表达」的周均分在第 8 周达到 81 分，第 9 周回落到 72 分。展开 **分周期的平均分和样本数**，再到 **评分明细** 打开那周的原对话。你可能发现，几次低分都出现在同时谈两个文件、却只说「改那个」的时候。下周可以只练一件事，**每次说出文件名和要改的那一列**。

<details>
<summary><strong>八项评分</strong> · 分数怎么算，哪些记录会进入曲线？</summary>

| 能力 | 权重 | 回看这一轮时，问问自己 |
| --- | ---: | --- |
| 意图 | 20% | 我想让 AI 交付什么结果？ |
| 信息 | 15% | 结合前文，它还缺什么材料？ |
| 逻辑 | 15% | 要求有冲突时，哪一条优先？ |
| 表达 | 15% | 我说的「那个」能唯一确定对象吗？ |
| 规划 | 10% | 哪一步值得先试一个样例？ |
| 节奏 | 10% | 现在发消息能改变下一步吗？等到什么时候再说？ |
| 纠偏 | 10% | 实际结果和预期差在哪儿？ |
| 认知 | 5% | AI 能看到什么？哪些结论需要我核实？ |

每个适用项给 0 至 100 的整数分，总分按适用项权重折算，保留一位小数。例如只有意图和信息适用，分别是 91 和 73 分，总分为 `(91 × 20 + 73 × 15) ÷ 35 ≈ 83.3`。没有机会表现的项目跳过。寒暄可以保留改写，跳过评分。

按本机日历查看最近 12 周、12 个月或最多 6 年。周一开始新一周。每个点只平均当期有该项分数的记录，缺数据的时期留空。可以按分析模型筛选。展开分数看具体依据、评分时间、模型，记录关联了对话时可跳回原会话。

早期的五项提示词评分和六项协作评分单独保留。打开旧轮可选 **按新标准重评**。缺项时可点 **重试评分**、**AI 改写** 或 **评估成功把握**。补评和补写会再请求分析模型，记录仍归在原来那一轮。

</details>

<a name="features"></a>

## 完整功能

| 我现在想做什么 | 去哪里 |
| --- | --- |
| [看一句话哪里容易被误解，直接改写](https://github.com/ye-zi-ming/dsh-backstitch#help) | 回答下方 → 帮帮我 |
| [增强提示词、显示评分、及时纠偏和选择分析模型](https://github.com/ye-zi-ming/dsh-backstitch#mode) | 输入框右侧的模型名称 → 回形针模式 |
| [按周、月、年看自己如何进步](https://github.com/ye-zi-ming/dsh-backstitch#growth) | 设置 → 回形针 → 学习进步 |
| [反复报错、返工时换个做法](https://github.com/ye-zi-ming/dsh-backstitch#coach) | 最新一轮回答下方的提醒 |
| [保存和复用经验，写入记忆或做成 Skill](https://github.com/ye-zi-ming/dsh-backstitch#notes) | 复盘 → 我的经验 |
| [验证哪种做法更有效](https://github.com/ye-zi-ming/dsh-backstitch#compare) | 做法对比 |
| [查 30 天统计、文件变化、重新说明和审批](https://github.com/ye-zi-ming/dsh-backstitch#history) | 更多 |
| [看模型会收到什么，管理本地数据和提醒](https://github.com/ye-zi-ming/dsh-backstitch#data) | 模型与隐私、命令和配置 |

<a name="help"></a>

### 帮帮我 · 一次看懂一轮对话

你说「就这么改」，AI 可能准备改整张表，而你只想先看一行。点 **帮帮我**，看它可能怎样理解、哪里容易走偏，以及下次遇到类似问题怎么判断。

<div align="center">

<picture><source media="(max-width: 600px)" srcset="assets/repair-zh-small.png">![回形针发现「就这么改」有歧义，建议先只改第一行，确认后再处理其余行。](assets/repair-zh.png)</picture>

</div>

在任意已完成的回答下都能点。旧回答移入鼠标或用键盘聚焦即可。复盘只读到选中的这一轮，结果自动保存。已有分析会直接打开。在 **设置 → 回形针 → 复盘** 点 **帮帮我**，定位的是主会话最近结束的一轮。

- **AI 改写** 保留原意，给你另一种说法。先点 **修改 → 保存** 可以调整措辞。**复制** 只取文字，**复制并提交** 会把它作为新消息发回当前对话。输入框里的草稿、引用和附件会保留。
- **何时开口** 有五种建议。缺材料就补充，有歧义先澄清，正准备改错文件要叫停，已经按约定试做就等待，样例出来后再核验。等待时仍能看「下次可用」的改写。
- **成功把握** 在 **查看评分依据** 中显示。分析模型根据原提示词、任务难度和执行条件，估计一次答对或做成的把握，给出高、中、低和理由。协作分很高时，缺少必要文件仍可能让成功把握很低。

<div align="center">

<picture><source media="(max-width: 600px)" srcset="assets/review-zh-small.png">![第 3 轮复盘示例。回形针建议等待第一行样例，并给出下次可用的提示词、八项协作评分和成功把握。](assets/review-zh.png)</picture>

</div>

<details>
<summary>改写、提交与失败重试</summary>

卡片显示保存状态和轮次。点 **关闭** 或在卡片内按 `Esc` 保留记录。提交前会核对笔记版本、当前主会话和发送权限。切换会话、只读或记录已被改动时，先核对最新内容。提交结果不确定时，先看对话末尾，避免重复发送。

模型答复被截断或格式不完整时，**编辑本地草稿** 可以从本地例句起步，改好再保存。已有可用建议但缺少评分时，仍能使用建议。

</details>

<a name="mode"></a>

### 回形针模式 · 在可能跑偏时提醒你

点输入框右侧的 **模型名称 → 回形针模式**。默认关闭，点一下即可切换。首次开启后，及时纠偏、对话评分和提示词增强默认打开，之后记住各项选择。关闭时取消排队中的分析，单次 **帮帮我** 仍可用。也可以在 **设置 → 回形针 → 更多** 切换。

<div align="center">

![回形针模式设置，包含及时纠偏、对话中显示评分、提示词增强和分析模型。](assets/mode-zh.png)

</div>

- **及时纠偏** 在最新消息可能导致误操作时给出提示。点 **怎么补救** 看可发的澄清句，或选 **忽略这次**。适合等待时会告诉你什么时候再开口。提醒复用本次分析结果，可能晚于 AI 的操作。
- **对话中显示评分** 在回答下方直接给出分数，点开可看依据。分析尚未完成、信息不足、超时、被截断或评分不完整时，会显示对应状态。缺失的分数不计为零。关闭显示后，**帮帮我** 和 **学习进步** 仍可看分。
- **提示词增强** 在输入框的模型名称旁显示 **增强**。点一下，先读原稿短评，再决定是否替换。可编辑、复制或保留原稿，替换后仍由你发送。
- **分析模型** 默认跟随会话，也可以另选一个模型做复盘。新模型用于之后的分析。需要接入其他服务时，先到 **DSH 设置 → 模型 → 添加模型提供商**，也可用自定义模型 API，再回来刷新列表并保存。

<div align="center">

![增强提示词时一次查看原稿评分、短评和可编辑的增强稿。](assets/enhance-zh.png)

</div>

**自己的进步，按自己的原话算。** 只看预览不会增加成长记录。若本对话下一条消息原样采用最新增强稿，发送后只存一次**原稿评分**，再次点 **帮帮我** 可直接看。若改过再发，则按最终文字分析。为避免重复消耗，未返回有效分数时不会静默重试。

<a name="coach"></a>

### 反复卡住 · 试一种不同的做法

同一工具连续失败、同类问题反复解释、交付后多次补改，或者同一项目在几个会话里反复出错，都可能触发本地提醒。它会建议你试一个具体动作，比如给出正反例、先做一个样例、用同一输入复测，或换个假设排查。

<details>
<summary>提醒怎样触发，怎样反馈和静音？</summary>

同一轮同一工具出现 3 次未恢复的失败，或最近 24 小时最后 6 轮中出现 2 轮亲自补改、2 轮重复纠正、同一文件在两轮交付后又有变化，或 3 轮报错等情况，都可能触发提醒。项目提醒回看最近 7 天，至少涉及 2 个会话和 3 个不同轮次。取消、明确的审批拒绝和普通搜索无匹配不会当成工具失败。提醒有冷却间隔，可静音 24 小时。

点 **复制试试** 后，如果你在 24 小时内继续同一会话，下一轮会询问一次效果。可查看上轮原句。**有用，存为经验** 会记下方法，**没用，换个思路** 会换建议，**没试** 会结束追问。点错可以在短暂显示的 **撤销** 中恢复。以后遇到类似问题，会优先考虑你确认有效的做法。

</details>

<a name="notes"></a>

### 我的经验 · 把有用的说法留给下次

**复盘 → 我的经验** 保存 AI 分析和手写笔记。也可以选 **自己写** 快记一句，在 **详细复盘** 里补充经过、做法和效果。标记 **待尝试、试过有效、需要调整**，以后从最新一轮的 **··· → 复用做法** 找回近期记录。

- **写入记忆** 适合稳定偏好，比如「批量处理前让我确认一行」。
- **做成 Skill** 适合反复用的流程，比如「核对列名 → 试做一行 → 验收日期 → 批量处理」。

<details>
<summary>编辑、删除、试用和导出的范围</summary>

在 **全部复盘** 可修改记录和改判线索。新笔记可撤销，已有记录可删除。删除笔记后，原对话、已保存的试用指令副本和已导出的文件会保留。快捷复用列表取最近更新的 10 条可用做法，排除标成「需要调整」的记录。

选择项目或全局范围，编辑内容，点 **预览文件** 核对路径和全文，再点 **确认写入**。预览有效 5 分钟。记忆追加到项目 `AGENTS.local.md` 或全局 `$DSH_HOME/AGENTS.md`，会检查重复。Skill 在项目 `.dsh/skills/<名称>/SKILL.md` 或全局 `$DSH_HOME/skills/<名称>/SKILL.md` 新建。同名 Skill 会提示换名。导出后可在新会话里检查效果。

</details>

<a name="compare"></a>

### 做法对比 · 先看一行，到底能少改几次？

选一条经验，点 **用这条做法试一次**。也能在最新一轮的 **··· → 试一种做法** 开始。完成后点 **记录结果**，或在 **做法对比** 补记已完成的任务。

下面的模拟示例中，同一类报价表任务各验收了 5 次。平常做法一次通过 2 次、亲自补改 2 次。先看一行后，一次通过 4 次、亲自补改 0 次。

<details>
<summary>看对比截图和验收规则</summary>

<div align="center">

![演示数据，平常做法和先试一行分别有 2/5 和 4/5 一次通过。](assets/compare-zh.png)

</div>

任务类型、模型和任务标签相同的试用归为一组，不同指令版本分开统计。用人工检查、样例对照或运行测试验收，记录 **一次通过、补充后通过、亲自补改、未完成**。未验收的任务可稍后补填。复制、提交或计划本身都不算通过。

标明模型且两种做法各有至少 3 次验收后，页面显示一次通过率和亲自补改率相差多少个百分点。混用验收标准时会提示。展开记录可核对困难、笔记和来源，也能修改、删除或再试一次。若问题集中在遗漏要求、步骤过多、随意猜测或缺少验证，页面会提示下一种可以试的做法。

</details>

<a name="history"></a>

### 统计与审批 · 找出返工发生在哪里

在 **更多** 查看 **近 30 天统计**、**变更线索** 和 **审批**。点数字能查到具体记录，回到原会话核实。

<details>
<summary>30 天对照、12 周趋势、线索确认和审批详情</summary>

- **近 30 天统计** 对照前 30 天的亲自补改、重新说明、记下经验和标为有用。补改和重说按会话和轮次分别计数，同轮补改多个文件算一轮。一个月内同类判断多次出现时，页面还会建议下次可以试什么。
- **变更线索** 展示近 12 周趋势、变化最多的文件和最近事件。插件把 AI 通过文件工具写入后的文件指纹与随后读到的内容对照，也会查找可能的重复解释。自动格式化也可能改变文件。回到 **复盘**，逐条确认是亲自补改、重新说明、正常迭代还是工具自动改动，也可以跳过或改判。
- **审批** 可按工作区、用户环境、系统级筛选，查看本周批准、全局安装及拒绝情况。展开可核对申请理由、脱敏命令、当时策略、实际审批决定、工具结果与同期文件变化。批准与实际执行分别记录。回形针只观察，审批仍由 DSH 处理。

</details>

<a name="data"></a>

### 模型与隐私

新分析和主动补评会把截至目标消息或轮次的最近对话发给所选分析模型。回形针模式会分析新消息，原样采用增强稿时复用原稿分析。点增强只发送当前普通文字草稿，不附带对话历史和附件。增强本身与正常聊天仍可能收费。模型支持时，仅为回形针的请求关闭深度推理，不影响主对话。云端服务可能收费。仅需本地记录时，关闭回形针模式，用 **自己写** 保存。反复受阻的本地计数无需模型。

<details>
<summary>发送范围、本地文件、命令和配置</summary>

最多取 8 条用户和助手正文。每条最多 1,000 个 UTF-16 代码单元，合计最多 5,000 个。发送前尽力脱敏，正文仍可能包含敏感信息。工具事件、推理、系统指令和附件块不纳入分析。手动分析、更换模型和导出需在运行 DSH 的本机操作。

| DSH 命令 | 用途 |
| --- | --- |
| `/backstitch` | 最近 30 天的线索、确认轮次和反馈摘要 |
| `/backstitch consents` | 查看审批摘要 |
| `/backstitch path` | 定位本机记录文件 |
| `/backstitch help` | 查看命令帮助 |

数据位于 `<profile>/backstitch/rework-ledger/`，按需创建。复盘与评分在 `reviews.json`，做法对比在 `trials.json`，模型与模式设置在 `review-model.json`，提醒在 `reminders.json`，原始线索在 `events.jsonl`，审批在 `consents.jsonl`。均为本地明文。卸载后记录仍在，审批默认保留 90 天，提醒使用最近 7 天的记录。文件损坏时先备份再修复。

在现有插件条目上调整配置。下面的示例开启会话提醒，每月最多提示 3 类重复问题。

```yaml
- id: backstitch
  name: dsh-backstitch
  config:
    enabled: true
    reminders: true      # 会话提醒
    monthlyCap: 3        # 每月页内建议类别上限，0 关闭
    maxBytes: 5242880    # 参与文件指纹核对的大小上限
    retentionDays: 90    # 审批记录保留天数
    ignore:
      - '**/*.snap'
      - 'tmp/**'
```

</details>

## 使用许可

© 2026 [Zi-Ming Ye](https://github.com/ye-zi-ming)。允许个人使用、单位内部统一部署和收费客户项目成果交付。禁止对外分发、转售或集成插件。[专有软件许可协议](LICENSE) · [反馈问题](https://github.com/ye-zi-ming/dsh-backstitch/issues)
