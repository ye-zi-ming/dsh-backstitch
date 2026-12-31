<div align="center">

<picture><source media="(max-width: 600px)" srcset="assets/cover-zh-small.png">![回形针 · dsh-backstitch — 模型在升级，你也一起进步吧！](assets/cover-zh.png)</picture>

[安装](https://github.com/ye-zi-ming/dsh-backstitch#install) · [怎么用](https://github.com/ye-zi-ming/dsh-backstitch#help) · [看进步](https://github.com/ye-zi-ming/dsh-backstitch#growth) · [手册](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md) · [English](README.en.md)

</div>

## AI 又理解错了，下一句该怎么说？

你想知道哪天**发货**，只说了「列出日期」。AI 交来一张整齐的表，填的却全是**报价日**。

**回形针**是 DeepSeek Harness（DSH）里的 AI 协作教练。它帮你找出哪里容易被误解，给出一句能直接补发的话，再教你怎么检查结果。回看成长曲线，你还能发现自己在哪些地方少走了弯路。

| 你现在想做什么 | 从这里开始 |
| --- | --- |
| 已经收到回答，感觉哪里不对 | 回答下方点 [帮帮我](https://github.com/ye-zi-ming/dsh-backstitch#help)，只看这一轮 |
| 还没发送，想先把话说清楚 | 打开 [回形针模式](https://github.com/ye-zi-ming/dsh-backstitch#mode)，点输入框里的 **增强** |
| 想知道自己有没有进步 | 打开 [学习进步](https://github.com/ye-zi-ming/dsh-backstitch#growth)，看分数和原对话 |

<a name="install"></a>

## 安装到 DSH

**升级到 DSH 0.4 后看不到「帮帮我」？** 请更新到回形针 **v0.1.6**。此版恢复输入框上方的纠偏提醒，也支持原有的 DSH 0.3 系列。若市场仍显示旧版，可直接用下方地址安装。完成当前任务后，完全退出并重新打开 DSH。

**还没装 DSH？** 先从 [DeepSeek 官网](https://www.deepseek.com/zh/download/) 下载 Windows 或 macOS 桌面版，打开后试着发一句话。能收到 AI 回复，就可以装回形针了。已装好插件的读者可以[直接做练习](https://github.com/ye-zi-ming/dsh-backstitch#help)。

1. 打开 DSH 桌面版，在左侧点 **插件**，再点右上角 **添加插件**。
2. 复制下面一整行，粘贴到弹窗顶部的输入框。Windows 和 Mac 通用。也可以右键或长按[安装链接](https://github.com/ye-zi-ming/dsh-backstitch/releases/latest/download/dsh-backstitch.tgz)，选择复制链接。

```text
https://github.com/ye-zi-ming/dsh-backstitch/releases/latest/download/dsh-backstitch.tgz
```

3. 核对地址来自本项目，点 **安装 → 立即启用**。在插件列表点 **回形针**。DSH 0.4 的详情页显示 **停用插件** 就说明已启用，不用再点。旧版界面请确认插件开关已打开。

<picture><source media="(max-width: 600px)" srcset="assets/first-enabled-zh-small.png">![回形针 v0.1.6 已启用，可看到「停用插件」按钮。](assets/first-enabled-zh.png)</picture>

**装好就能用「帮帮我」。** 「回形针模式」是另一个开关，默认关闭。先试一轮，不用改设置。

[看安装步骤图](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md#install) · [Windows 离线包](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.6/dsh-backstitch-0.1.6-Windows.zip) · [macOS 安装包](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.6/dsh-backstitch-0.1.6.tgz) · [Web 版和升级方法](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md#other-install)

<a name="help"></a>

## 第一次怎么用 · 让 AI 把日期填对

这次练习只做一件事，**把含糊的词说具体**。下图用虚构数据演示，蓝框标出要点的按钮。无需上传文件。AI 分析可能消耗额度，回答和分数会因模型而异。

### 1　复制这段话，发给 AI

在 DSH 点 **新会话**。假设你要给活动订杯子，最关心哪天发货。把下面的文字粘贴进去，点发送。

```text
帮我把这两家店的报价做成表格，
列出店名、单价和日期。
青禾店：杯子每个 18 元，
3 月 2 日报价，3 月 7 日发货。
白帆店：杯子每个 16 元，
3 月 3 日报价，没说哪天发货。
```

### 2　回答结束后，点「帮帮我」

把鼠标移到回答下方，找复制、点赞旁边的**两颗星**。窗口较窄时，只显示图标。以前的回答也能这样看。

<picture><source media="(max-width: 600px)" srcset="assets/first-help-zh-small.png">![示例中 AI 把 3 月 2 日和 3 月 3 日当成了日期。蓝框里是回答下方的帮帮我。](assets/first-help-zh.png)</picture>

看一眼「日期」列。这里的 3 月 2 日和 3 月 3 日是报价日。AI 要是已经分清两种日期，就直接去[第 4 步核对](https://github.com/ye-zi-ming/dsh-backstitch#check)。如果它反问你要哪种日期，回一句「发货日，没写的标待确认」就够了。

### 3　先读原因，再选一句补救的话

看卡片里的 **AI 可能怎么理解** 和 **AI 改写**。这次需要补充两点，日期指发货日，缺少的信息不要猜。

<picture><source media="(max-width: 600px)" srcset="assets/first-review-zh-small.png">![复盘卡解释了两种日期的区别，并给出补充说明。复制并提交会直接发出这句话。](assets/first-review-zh.png)</picture>

- 想先改两个字，点 **复制**，粘贴到输入框，改好后自己发。
- 建议正合适，点 **复制并提交**，这句话会**立即发到当前对话**，不用再点发送。
- 只想看看，点 **关闭**。分析已经保存，「写入记忆」和「做成 Skill」都可以跳过。

还没发补充说明，又觉得卡片里的建议不合用？把下面这句发到原对话即可。

```text
请把「日期」改成「发货日」。
只用我提供的信息，
没说发货日的填「待确认」，
不要用报价日代替。
```

<a name="check"></a>

### 4　核对两格，就知道改对没有

| 店名 | 单价 | 发货日 |
| --- | --- | --- |
| 青禾店 | 18 元 | **3 月 7 日** |
| 白帆店 | 16 元 | **待确认** |

青禾店写的是发货日，白帆店没有凭空多出日期。两格都对，就可以收工了。下次可以一开始就说「列出店名、单价、发货日，没写的标待确认」。

> **记住这一招**　给 AI 一个准确的列名，再告诉它缺了怎么办。做报销单时，试着把「金额」说成「实付金额」。做日程时，把「时间」说成「会议开始时间」。

<a name="mode"></a>

## 发送前怎么用 · 写一条可以直接发群里的通知

**想让回形针自动检查新消息时，再打开这个模式。** 开启后会自动分析新消息，可能消耗模型额度。只想偶尔复盘，可以一直用上面的「帮帮我」。

### 1　点输入框右下方的模型名称

菜单里打开 **回形针模式**。你看到的名称取决于当前模型，图里用「示例模型」演示。第一次开启后，**及时纠偏、对话中显示评分、提示词增强** 都已打开。关掉设置面板即可回到对话。

<div align="center">

![先点输入框右下方的模型名称，再打开回形针模式开关。](assets/first-mode-zh.png)

</div>

### 2　写下草稿，先别发送

```text
帮我写个读书会通知，
周六下午三点，图书馆二楼，
记得带书。
```

点模型名称旁的魔杖 **增强**。右边的箭头是发送键，等改好再点。

<picture><source media="(max-width: 600px)" srcset="assets/first-composer-zh-small.png">![蓝框圈出增强按钮。窄屏时显示一根魔杖。](assets/first-composer-zh.png)</picture>

### 3　看原稿评分，选「替换草稿」

时间、地点都写清了，缺的是**发给谁、发在哪里**。「读书群里的一条短消息」和「张贴在图书馆的公告」，写法很不一样。

<div align="center">

![原稿评分为示例值。可以编辑增强预览，点保留原稿或替换草稿。](assets/first-enhance-zh.png)

</div>

**替换草稿只改输入框。** 看清楚时间、地点、带书这三件事都在，再点发送。想用自己的写法就选 **保留原稿**。

### 4　看回答下方的「原稿评分」

<picture><source media="(max-width: 600px)" srcset="assets/first-score-zh-small.png">![群通知下方显示原稿评分。点分数就能打开这轮的评分依据。](assets/first-score-zh.png)</picture>

点分数看依据。这里的 **84.5** 评的是你最初写的那句话。只看预览不会增加记录。同一对话里，下一条消息原样采用最新增强稿，回形针就沿用这次分析，省下一次复盘请求。如果改过再发，就分析实际发出的文字。

<a name="growth"></a>

## 怎么看自己有没有进步？

1. 左侧点 **插件 → 回形针**。在详情页的 **包含的组件** 里再点一次 **回形针**，选 **学习进步**。也可从 **设置 → 回形针** 进入。[看入口截图](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md#growth)
2. 点 **周**，将 **查看分数** 从「总分」切到 **表达**，尽量选同一个评分模型。
3. 展开下面的 **评分明细**，挑一条记录点 **打开原对话**。找一个当时没说清的词，下次只练这一处。

![48 条模拟记录中的表达分数，按最近 12 周显示趋势。](assets/progress-zh.png)

刚开始只有一个点很正常。图中是 48 条演示记录。分数回落时，可以像查「日期」那样找一个具体例子。想知道改法有没有帮上忙，再看同类任务**一次做对了几次、还有几次得自己修**。[试试做法对比](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md#compare)

<a name="features"></a>
<a name="coach"></a>
<a name="notes"></a>
<a name="compare"></a>
<a name="history"></a>

## 还可以怎样用？

| 遇到这种情况 | 试试这个操作 |
| --- | --- |
| AI 还在按约定出样例，我该不该催？ | [看等待或叫停的时机](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md#timing) |
| 同一个地方改了好几次还不对 | [试试另一种检查结果的办法](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md#coach) |
| 一句话很好用，下次还想照着做 | [在「我的经验」里复用、写入记忆或做成 Skill](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md#notes) |
| 想知道自己有没有少返工 | [看近 30 天统计、变更线索和审批](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md#history) |
| 想换一个便宜些的模型来分析 | [选择分析模型，了解费用和隐私](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md#data) |

<a name="data"></a>

## 遇到问题，先看这里

- **找不到「帮帮我」**　等 AI 回答结束，把鼠标移到回答下方。仍没有就去插件列表确认已启用。升级后完整退出并重开 DSH。
- **找不到「增强」**　打开模型菜单，确认「回形针模式」和「提示词增强」都开着。先输入一句普通文字，窄屏找魔杖图标。
- **没有分数**　「协作评分中」表示还在等。寒暄或信息不足可能不评分。模型超时或输出被截断时，可以点「帮帮我」重试，可能消耗额度。
- **想停止自动分析**　再次点模型名称，关掉「回形针模式」。关闭「对话中显示评分」只会隐藏分数。

**隐私与费用**　新复盘会把相关对话发给所选模型，增强只提交草稿正文。云端模型可能收费。第一次练习请用虚构资料，别贴密码或客户隐私。[了解发送范围](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md#data)

---

[v0.1.6 下载与更新](https://github.com/ye-zi-ming/dsh-backstitch/releases/tag/v0.1.6) · [完整手册](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.zh.md) · [DSH 插件市场](https://awesome-dsh-plugin.com/zh/p/ye-zi-ming/dsh-backstitch/) · [反馈问题](https://github.com/ye-zi-ming/dsh-backstitch/issues)

© 2026 [Zi-Ming Ye](https://github.com/ye-zi-ming) · [专有许可](LICENSE)。个人、单位内部和收费客户项目可用。禁止对外分发、转售或集成插件。
