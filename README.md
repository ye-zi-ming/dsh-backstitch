<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/cover-zh-small.png">
    <img src="assets/cover-zh.png" width="100%" alt="回形针 · dsh-backstitch — 模型在升级，你也一起进步吧！">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/dsh-backstitch-0.1.4.tgz"><img alt="下载 macOS 插件包 (.tgz)" src="assets/mac.svg" width="130"></a>
  <a href="https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/dsh-backstitch-0.1.4-Windows.zip"><img alt="下载 Windows 离线包 (.zip)" src="assets/windows.svg" width="136"></a>
</p>

<p align="center"><a href="https://github.com/ye-zi-ming/dsh-backstitch/releases/tag/v0.1.4">v0.1.4</a>　·　<a href="#install">安装指南</a>　·　<a href="README.en.md">English</a></p>

**你说「就这么改」，AI 会先试一行，还是直接改完整张表？**

回形针是 DeepSeek Harness（DSH）里的 AI 协作教练。它帮你看清一句话可能带来的两种结果，给你一句可以直接发的改写，也会告诉你什么时候等一等更合适。

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/repair-zh-small.png">
    <img src="assets/repair-zh.png" width="715" alt="回形针发现「就这么改」有歧义，建议先只改第一行，确认后再处理其余行。">
  </picture>
</p>

<a name="install"></a>

## 安装到 DSH

在桌面版打开 **插件 → 添加插件**。按系统选一个包，找到安装地址。

| 系统 | 下载后怎么做 |
| --- | --- |
| [macOS · 下载插件包](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/dsh-backstitch-0.1.4.tgz) | 保留 `.tgz` 文件。在 Finder 选中文件，按 `⌥⌘C` 复制完整路径。 |
| [Windows · 下载离线包](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/dsh-backstitch-0.1.4-Windows.zip) | 右键选「全部解压」，打开 `START.html`，点 **复制安装地址**。保留里面的 `.tgz`。 |

把地址粘贴到 **包名或地址**，点 **安装 → 立即启用**。升级时先等手头任务结束，再完整退出并重开 DSH。

<details>
<summary>直接用链接安装、Web 版命令和校验值</summary>

桌面版也可以把下面的链接直接粘贴到 **包名或地址**。如果浏览器自动解压了下载文件，用这个办法最方便。

```text
https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/dsh-backstitch-0.1.4.tgz
```

Web 版在运行 DSH 的电脑上安装。打开终端，切换到存放 `.tgz` 的目录，按系统执行一条命令。

**Windows PowerShell**

```powershell
dsh.cmd plugin --profile web add ("file:" + (Resolve-Path -LiteralPath ".\dsh-backstitch-0.1.4.tgz" -ErrorAction Stop).Path.Replace('\','/'))
```

**macOS / Linux**

```sh
dsh plugin --profile web add "file:$PWD/dsh-backstitch-0.1.4.tgz"
```

用 `web` 配置重启 DSH，再刷新页面。桌面版和 Web 版分别安装、分别保存记录。插件要求 DSH `^0.3.0-rc.2`、Node.js `^22.19.0 || >=24.0.0`。桌面版自带运行环境。

[下载 SHA-256 校验值](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/SHA256SUMS) · [所有发行文件](https://github.com/ye-zi-ming/dsh-backstitch/releases/tag/v0.1.4)

</details>

## 第一次用，点「帮帮我」

在任意一轮已完成的回答下，点复制和点赞旁的 **帮帮我**。回形针会解释 AI 可能怎样理解你的话，并给出 **AI 改写**。点 **复制** 可以自己再改，点 **复制并提交** 会把这句话作为新消息发回当前对话。

比如你发现 AI 把两列日期弄反了。试试在一句话里说清 **哪里错了、先做多少、什么时候停**。

> 请按原表的报价日期整理，先展示第一行修改前后的对照。我确认后，再处理其余行。

这时你可以先等样例。等第一行出来，再核对日期。如果 AI 准备直接改整表，就该及时叫停。

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/review-zh-small.png">
    <img src="assets/review-zh.png" width="677" alt="第 3 轮复盘示例。回形针建议等待第一行样例，并给出下次可用的提示词、八项协作评分和成功把握。">
  </picture>
</p>

*图中对话与分数使用演示数据。*

**协作评分** 看你这轮怎么表达和判断。**成功把握** 看原提示词让 AI 一次答对或做成任务的可能性。即使你说得很清楚，AI 读不到原表时，成功把握也可能很低。

## 想让它主动提醒你？

点输入框右侧的 **模型名称 → 回形针模式**。开启后会自动分析每条新发的文字消息。有歧义、前后要求冲突或可能打乱任务节奏时，输入框上方会给出提醒。点 **怎么补救** 看建议，发不发送由你决定。

<p align="center"><img src="assets/mode-zh.png" width="260" alt="回形针模式设置，包含及时纠偏、对话中显示评分和分析模型。"></p>

回形针模式默认关闭。点模式名称可以切换分析模型，或只关掉对话里的分数。**帮帮我** 随时可以单独使用。

## 怎样知道自己进步了？

在 **设置 → 回形针** 里，选一个你经常遇到的问题。

| 想知道什么 | 去哪里看 |
| --- | --- |
| 最近说得更清楚了吗？ | **学习进步** 按周、月、年看趋势，选同一个分析模型，展开分项依据。 |
| 先试一行真的少返工了吗？ | **做法对比** 用同一套标准验收相似任务，对比一次通过和亲自补改的次数。 |
| 上次那句好用的提示词在哪？ | **复盘 → 我的经验** 回看改写。长期偏好可以写入记忆，重复流程可以做成 Skill。 |

<details>
<summary>八项怎么打分？旧记录怎么办？</summary>

意图 20%，信息、逻辑、表达各 15%，规划、节奏、纠偏各 10%，认知 5%。每项满分 100 分，只计算当时有机会表现的项目。纯寒暄可以保留改写，跳过评分。

成功把握分高、中、低三档，由分析模型根据任务难度、已有信息和执行条件估计。验收时还得核对实际结果。旧记录保留原分，可以按新标准重评、补写提示词或补评成功把握。每次主动补评或补写都会请求一次模型。

</details>

<details>
<summary>数据存在哪里？什么时候会调用模型？</summary>

手动点 **帮帮我** 发起新分析，或开启 **回形针模式** 后发送消息时，插件会把截至目标轮次或消息的最近对话交给所选分析模型。最多 8 条，发送前尽力脱敏。云端模型可能产生费用。自动提醒可能晚于 AI 的实际操作。

笔记保存在本机 DSH 配置目录的 `backstitch/rework-ledger/`，为明文文件。卸载插件后记录仍在。只想手写时，关闭回形针模式，选择 **自己写**。反复报错和返工的本地计数无需模型。

在 DSH 输入 `/backstitch path` 查看数据路径。写入记忆或生成 Skill 需要预览并确认。

</details>

## 使用许可

© 2026 [Zi-Ming Ye](https://github.com/ye-zi-ming)。允许个人使用、单位内部统一部署和收费客户项目成果交付。禁止对外分发、转售或集成插件。[专有软件许可协议](LICENSE) · [反馈问题](https://github.com/ye-zi-ming/dsh-backstitch/issues)
