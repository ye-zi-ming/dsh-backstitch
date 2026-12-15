<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="assets/cover-zh-small.png">
  <img width="100%" src="assets/cover-zh.png" alt="回形针 · dsh-backstitch — 模型在升级。你的用法呢？">
</picture>
</p>

<p align="center">
  <a href="https://github.com/ye-zi-ming/dsh-backstitch/releases/tag/v0.1.3"><img src="assets/get-zh.svg" alt="获取插件" width="100" height="32"></a>
  <a href="#install"><img src="assets/guide-zh.svg" alt="安装指南" width="100" height="32"></a>
  <a href="README.en.md"><img src="assets/to-en.svg" alt="English" width="94" height="32"></a>
</p>

<p align="center"><strong>同一个模型，换一种配合方式。</strong><br><em>Get more from the model you already use.</em></p>

你可能记得上一次换了什么模型。可上周有几次，你对 AI 说完「还是不对」，最后自己动手改了？

**回形针记录你怎么用 AI。** 在 DeepSeek Harness 里，它帮你找出哪些要求总得说两遍，哪些活儿经常要自己收尾。卡住时，它会建议你换个问法、把任务拆小，或者先说清楚怎样才算完成。下一次，用同一个模型试试，看看还要不要返工。

## 说了三遍，还是同一个日期

假设有 200 份表格要统一日期格式。你想先看一个样例，模型却反复给出同一个答案。回形针提醒你，先让它把两种理解都写出来。

<p align="center">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/example-zh-dark-small.png">
  <source media="(max-width: 600px)" srcset="assets/example-zh-small.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/example-zh-dark.png">
  <img width="100%" src="assets/example-zh.png" alt="同一次日期任务。说「还是不行」得到了相同日期。请模型先给出两种理解的样例，得到两种写法供选择。">
</picture>
</p>

这次换的是**你给模型的下一步任务**。先选对一行的格式，再放手让它处理 200 份表格。

<details>
<summary><strong>看原对话</strong>　同一个 Qwen3 4B Instruct，换问法前后发生了什么</summary>

这是隔离环境里的本地对话。任务是模拟的，模型回复和插件反馈来自实际运行。没有处理真实表格。

**第一次，模型又给出了同一个日期。** 回形针根据连续纠正给出建议。

![连续纠正后出现的提示和「复制试试」操作](assets/02-reminder.png)

**第二次，模型给出了两种写法。** 你可以判断有没有帮助，也可以换个思路。

![同一会话下一轮的回答，以及有用、没用、没试三个选项](assets/03-followup.png)

</details>

## 先换一个习惯

| 碰到的情况 | 下一句可以这样说 |
| --- | --- |
| **没说清** · 解释了好几轮 | 「先给我一个符合要求的例子，再给一个很像、但不合格的例子。」 |
| **一次交得太多** · 改好一处又坏一处 | 「先改一张表，列出你动过的列。我确认后再批量做。」 |
| **验收太晚** · 合并后旧功能失效 | 「合并后重跑第一阶段的全部用例，列出没通过和没跑的项。」 |

同一段对话或同一项目反复受阻时，回形针会在回答下方提醒。**复制试试** 只复制文字。24 小时内继续原对话，下一轮它会问一次效果。你也可以把提醒静音 24 小时。

<details>
<summary>如何反馈、换个思路或撤销静音</summary>

点 **查看上轮原句** 可以核对当时建议，改写后的内容不会自动同步。

- **有用，存为经验** 保存这条做法。再次采用已有经验时，点 **有用** 不会重复建笔记。
- 选择 **没用，换个思路** 可换一条建议。选择 **没试** 会结束追问，不计成效。
- 可以静音 24 小时。误点静音或反馈时，留意短暂出现的 **撤销**。

报错可能源自输入、依赖或权限。提示只提供检查方向，插件不会给人或模型打分。

</details>

## 想记下这一轮，点一下笔

1. 找到任意一轮已结束的回答，在复制、点赞旁点 **记一笔**。旧回答把鼠标移上去就能看到，窄屏认笔形图标。
2. 选 **AI 读上下文记录**，得到一条改进建议和一段可直接使用的提示词。想按自己的理解记，就选 **自己写**。
3. 看到 **已自动保存** 或 **已保存**，点 **关闭** 就好。以后从 **设置 → 回形针 → 我的经验** 找回。

![DSH 里的 AI 复盘卡片，包含建议、可复制的下一句和关闭按钮](assets/01-review.png)

**复制** 方便你再改两句。**复制并提交** 会立即把卡片中的提示词作为新消息发到原对话末尾，可能产生模型费用。输入框已有的草稿、引用和附件都会保留。

<details>
<summary>修改、撤销和删除，或把好做法写进记忆和 Skill</summary>

在设置页点 **＋ 记一笔** 会定位当前主会话最近结束的一轮。无法定位时可以写独立笔记，保留复制，不提供提交。对同一轮再次点 AI 会打开原记录，不重复请求模型。

- **复制** 只复制提示词，保留换行。要改内容，先点 **修改 → 保存**。
- **复制并提交** 把同一段文字发到原会话末尾，作为一条新消息交给聊天模型，可能消耗额度。已有草稿、引用和附件留在输入框。会话已切换、目标不明确或只读时，提交会停用。
- 复制失败不会发送。记录已变化时请先核对新版本。提交结果不明时请先查看会话，插件不会自动重发。
- 新记录可点 **撤销 → 确认撤销**。再次打开旧记录时用 **删除复盘 → 确认删除**。删除笔记不会撤回已发送的消息，也不会删除试用记录或已导出的文件。

若更新后旧版后端仍在运行，点击复制或提交时可能临时读取最多 10 条最近保存的可复用做法来核对当前记录。无法核对时操作会停止。请完整重启 DSH 后再试。

多数复盘只需看完关闭。有可复用正文时，可以从卡片或“我的经验”选择 **写入记忆** 保存长期偏好，或 **做成 Skill** 整理触发条件、步骤和验收方法。

选择项目或所有 DSH 项目，编辑内容，点 **预览文件** 核对路径和全文，最后点 **确认写入**。复盘经过、审批记录和试用统计不会自动附带。导出的内容可能被模型读取，项目文件也可能进入版本控制。

</details>

## 这次改法，真的省事了吗？

打开 **设置 → 回形针**，看最近 30 天里，你有几轮**亲自补改**，几轮**重新说明**。点数字可以回到具体线索。同一轮修了四个文件，也只算一轮。

想知道「先给一个样例」值不值得保留？在 **我的经验** 展开一条记录，点 **用这条做法试一次**。下次做同类任务时，保持模型和验收方式一致，记下结果，再到 **做法对比** 看哪种方法更常一次通过。

<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="assets/practice-zh-small.svg">
  <img width="100%" src="assets/practice-zh.svg" alt="示例数据。每组验收五次，平常做法一次通过一次、亲自补改两次，先给示例一次通过三次、亲自补改一次。">
</picture>
</p>

图里展示的是同类任务的示例记录。你真正要看的，是自己下一次还需不需要接手。

<details>
<summary><strong>查看对比示例</strong>　怎样读懂一次通过率和亲自补改率</summary>

**下图使用演示数据。** 这些数字只说明怎么看图，无法预测你的结果。

![同类任务下平常做法和给出示例两组已验收任务的演示对比](assets/05-compare.png)

展开“我的经验”里的一条，点 **用这条做法试一次**，或从最新回答旁的 **··· → 试一种做法** 开始。完成任务后点 **记录结果**。已经做完的任务也可以在 **做法对比** 里补记。复制、提交和计划都不会自动算作验收。

保持任务类型、模型标签、任务标签和验收方式一致，分别记录平常做法和新做法。一次通过率、亲自补改率只用已验收任务作分母。标明模型且两种做法各至少 3 个已验收样本后，才显示百分点差。检查方式不一致时会提示。任务难度和记录选择也会影响比较结果。

</details>

<details>
<summary>回看经验、确认文件变化或查看审批记录</summary>

![设置页的个人经验、原会话入口和试用反馈](assets/04-experience.png)

**设置 → 回形针** 每次显示一条待确认线索。文件变化可标为 **我补改了**、**正常迭代** 或 **工具自动改动**。也可跳过。误选时点 **改判**，以后可从 **全部复盘** 修改。审批先点 **查看审批内容** 核对具体操作和范围。

近 30 天的 **亲自补改** 和 **重新说明** 分开按会话、轮次计数，按最早发现时间归期。同轮补改 4 个文件只算 1 轮。点数字可查证据。手写和 AI 笔记按首次保存时间统计，有用反馈按实际标记时间统计。提醒反馈不会多算一条主动笔记。旧记录时间不明时单列。

**更多** 可对照前 30 天，查看 12 周原始线索趋势和独立审批账。点本周系统级批准数，只显示本地周一零时以来的对应批准。点 **查看全部** 恢复保留期内的明细。批准、工具结果和同期文件变化分别显示。

</details>

<a name="install"></a>

## 安装

**v0.1.3**　[通用插件包 (.tgz)](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3.tgz) · [Windows 离线包 (.zip)](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3-Windows.zip) · [校验值](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/SHA256SUMS) · [使用许可](LICENSE)

Windows 11 ARM64 已通过 DSH Web 界面安装和回看测试。桌面版和 Web 版分别安装、分别保存记录。

**Windows 和 macOS 桌面版**

1. 在 DSH 打开 **插件 → 添加插件**，把下面的链接粘贴到 **包名或地址**。
2. 点 **安装**。看到「已安装」后，再点 **立即启用**。
3. 打开 **设置 → 回形针**。完成一轮对话后，在回答的复制按钮旁找 **记一笔**。

```text
https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3.tgz
```

<details>
<summary><strong>Windows 下载慢、安装失败，或已经拿到离线包？</strong></summary>

**下载**　将 [Windows 离线包](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3-Windows.zip) 全部解压到固定目录，打开 `START.html`，点 **复制安装地址**，粘贴到 DSH 的 **包名或地址**。请保留文件夹里的 `.tgz`，无需再次解压。

**核验**　在 `.tgz` 所在文件夹里打开 PowerShell，用下面的命令计算摘要，与**同版本**的 [SHA256SUMS](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/SHA256SUMS) 核对。示例对应 v0.1.3，其他版本请用随附的文件名和摘要。两者不一致时不要安装。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\dsh-backstitch-0.1.3.tgz
```

**从本地安装**　将安装包保存在固定目录。复制完整路径，去掉首尾双引号，填入 **包名或地址**，例如 `D:\DSH 插件\dsh-backstitch-0.1.3.tgz`。切换 npm 镜像通常无法解决 GitHub 直链的网络问题。

**升级**　先让任务完成。Windows 请从[系统托盘菜单](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/desktop/README.zh.md)退出 DSH，macOS 按 `⌘Q`，再重新打开。桌面版和 Web 版的配置及记录相互独立。

</details>

<details>
<summary><strong>Web 版安装</strong>　Windows PowerShell、macOS 和 Linux</summary>

在运行 DSH 的电脑上执行相应命令。Windows 若找不到 `dsh.cmd`，请先在桌面版中注册 dsh 命令或安装 DSH 命令行工具，再打开新终端。

Windows PowerShell

```powershell
dsh.cmd plugin --profile web add https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3.tgz
```

macOS 或 Linux

```sh
dsh plugin --profile web add https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3.tgz
```

用 `web` 配置重启服务，刷新页面。

</details>

插件兼容 DSH `^0.3.0-rc.2`，插件自身的 Node.js 范围为 `^22.19.0 || >=24.0.0`。桌面版使用内置运行环境。单独安装 DSH 命令行时，请以 DSH 的要求为准，例如 `@deepseek-ai/dsh@0.3.0-rc.2` 要求 Node.js `^24.22.3 || >=26.13.1`。

## 模型和隐私

提醒在本机运行。点 **AI 读上下文记录** 时，所选模型会收到截至这一轮的最近对话片段，可能产生费用。**敏感项目建议选「自己写」。** 脱敏可能遗漏人名、带空格的路径或网络共享地址。记录保存在本地明文文件中，卸载插件不会自动清除。

<details>
<summary>更换复盘模型、查看发送范围或处理不完整的回答</summary>

AI 复盘、更换模型和导出要在运行 DSH 的本机操作。

在 **记一笔 → 复盘模型 → 更换** 或 **设置 → 回形针 → 更多 → 复盘模型** 中选好模型，点 **保存复盘模型**。默认跟随当前会话。更换只影响新复盘，聊天模型保持原样。

找不到模型时，在 **DSH 设置 → 模型 → 添加模型提供商** 中接入，也可以配置 **自定义模型 API**。回到 **回形针**，点 **刷新列表**。密钥与服务地址由 DSH 管理。所选模型不可用或当前会话模型无法确认时，插件会暂停新复盘，可以重新选择或手写。

**隐私**　自动提醒在本机运行。点选 AI 复盘时，会将截至目标轮次的最近最多 8 条用户与助手正文尽力脱敏后发送给所选模型。每条最多 1,000 个 UTF-16 代码单元，合计最多 5,000 个。后续轮次、工具事件、推理、系统指令和附件块不会纳入。文字仍可能含敏感信息，云端服务可能收费。敏感内容请选 **自己写**。

回形针会先按这一轮的线索准备一份参考草案，再请所选模型结合上下文改写。小模型可能照搬草案或误解任务，提交前请核对。如果回答被截断或不完整，插件不会自动保存或重新调用模型。可以选 **编辑本地草稿**，按实际情况修改后手动保存。

</details>

<details>
<summary>命令、配置和本地数据文件</summary>

```text
/backstitch            近 30 天线索、确认轮次、文件数、笔记、反馈和待确认数
/backstitch consents   审批记录摘要
/backstitch path       events.jsonl 的绝对路径
/backstitch help       命令帮助
```

### 配置和本地数据

使用现有 DSH 插件配置时，在已有的 `backstitch` 条目上设置参数，避免重复加载。下面是插件条目的示意。

```yaml
- id: backstitch
  name: dsh-backstitch
  config:
    enabled: true
    reminders: true     # 会话内反复受阻提醒
    monthlyCap: 3        # “更多”页每月最多建议类别数，0 关闭
    maxBytes: 5242880    # 单个文件参与哈希的字节上限
    retentionDays: 90    # 只清理审批记录
    ignore:
      - '**/*.snap'
      - 'tmp/**'
```

本地数据文件位于 `<profile>/backstitch/rework-ledger/`，按需创建。桌面默认目录通常为 `~/.dsh/profiles/desktop/backstitch/rework-ledger/`。

| 文件 | 内容 | 保留方式 |
| --- | --- | --- |
| `events.jsonl` | 文件哈希、路径、消息 ID、命中词等原始线索 | 追加，长期保留 |
| `consents.jsonl` | 审批决定、脱敏后的命令或目标、范围和执行线索 | 默认 90 天，加载时和每小时清理 |
| `reviews.json` | 个人判断、复盘经过、下次做法和效果 | 单独保存，可修改和删除，审批过期后笔记仍保留 |
| `trials.json` | 任务、模型标签、试用指令副本和验收结果 | 单独保存，可修改或删除 |
| `review-model.json` | 复盘提供商 ID、模型 ID 和设置版本，或跟随会话 | 更换并保存后创建，不保存 API 密钥 |
| `reminders.json` | 失败计数、静音和试用反馈 | 最多 500 条，读取近 7 天，写入时清理 |

数据是本地明文，卸载不会自动删除。路径和手写笔记可能含有敏感信息。自动提醒不调用模型。

此版本仅随附预构建的宿主端和界面端。安装时不运行构建脚本。请保留本包中的许可文件。

</details>

## 使用许可

[专有软件许可协议](LICENSE)允许个人使用，也允许单位为内部团队统一安装和使用。你可以接收费项目，向客户交付工作成果。禁止对外分发或转售插件，也禁止将它嵌入其他产品或服务。

© 2026 [Zi-Ming Ye](https://github.com/ye-zi-ming)　·　[English](README.en.md)　·　[发行版本](https://github.com/ye-zi-ming/dsh-backstitch/releases)
