# Paperclip · Illustrated user guide

[Try your first review](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#help) · [Enhance a draft](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#mode) · [简体中文](GUIDE.zh.md)

Enable **dsh-backstitch** in **Plugins** to use it. **Paperclip mode in the message box** turns on automatic analysis of new messages. For occasional reviews, enable the plugin and leave the mode off.

[Install](#install) · [Feature index](#features) · [Find your scores](#growth) · [When to speak](#timing) · [Compare](#compare) · [Cost and privacy](#data)

<a name="install"></a>

## Install the desktop plugin

1. Open [DeepSeek Harness for desktop](https://www.deepseek.com/en/download/) and check that AI can reply to a message.
2. Click **Plugins** on the left and **Add plugin** at the top right. Use the main button. The small arrow shows other installation options.
3. Copy the entire line below into the field at the top of the dialog. Earlier versions may label it **Package name or address**.

```text
https://github.com/ye-zi-ming/dsh-backstitch/releases/latest/download/dsh-backstitch.tgz
```

![Paste the link into the outlined field and select Install at the bottom.](assets/first-install-en.png)

4. The field may show only part of the address. Check that the full link ends in `dsh-backstitch.tgz`, then click **Install**. When prompted, choose **Enable now**.
5. Select **dsh-backstitch** in the plugin list. If DSH 0.4 shows **Disable**, the plugin is enabled. In the earlier layout, look for a switch that is on. Return to your chat and [try Help](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#help).

<picture><source media="(max-width: 600px)" srcset="assets/first-enabled-en-small.png">![dsh-backstitch v0.1.6 is enabled. Its button reads Disable.](assets/first-enabled-en.png)</picture>

You can also search for `dsh-backstitch` in the [DSH plugin market](https://awesome-dsh-plugin.com/p/ye-zi-ming/dsh-backstitch/). While the catalog shows an older release, the link above installs the latest one. If you're upgrading, see the steps below.

<a name="other-install"></a>

## DSH Web, offline installation and upgrades

**Missing Help after a DSH 0.4 upgrade?** Update to **v0.1.6**. This release restores coaching reminders above the message box and keeps DSH 0.3 support. If the market still shows an older version, use the address below. Finish any active tasks before fully quitting and reopening DSH.

If you use the DSH desktop app, the steps above are all you need. If you start a DSH server and connect through a browser, expand the Web instructions.

<details>
<summary><strong>Install online for DSH Web</strong> · Windows PowerShell, macOS and Linux</summary>

For **DSH Web**, run one command on the computer hosting the service.

**Windows PowerShell**

```powershell
dsh.cmd plugin --profile web add https://github.com/ye-zi-ming/dsh-backstitch/releases/latest/download/dsh-backstitch.tgz
```

**macOS / Linux**

```sh
dsh plugin --profile web add https://github.com/ye-zi-ming/dsh-backstitch/releases/latest/download/dsh-backstitch.tgz
```

Restart the service with the `web` profile and refresh the page. Desktop and Web use separate installations and records. Desktop includes its runtime. The plugin targets DSH `^0.3.0-rc.2 || ^0.4.0-rc.1` and Node.js `^22.19.0 || >=24.0.0`.

</details>

**Need an offline copy?** Download v0.1.6 for your system.

<div align="center">

[![Download for macOS (.tgz)](assets/mac.svg)](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.6/dsh-backstitch-0.1.6.tgz) [![Download for Windows (.zip)](assets/windows.svg)](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.6/dsh-backstitch-0.1.6-Windows.zip)

</div>

<details>
<summary>Offline installation, upgrades and checksums</summary>

| Platform | After downloading |
| --- | --- |
| [macOS · Plugin package](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.6/dsh-backstitch-0.1.6.tgz) | Keep the `.tgz` intact. Select it in Finder and press `⌥⌘C` to copy its full path. |
| [Windows · Offline kit](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.6/dsh-backstitch-0.1.6-Windows.zip) | Right-click the ZIP, select **Extract All**, open `START.html` and choose **Copy address**. Keep the `.tgz` inside. |

Open **Plugins → Add plugin** and paste the path into the top field. Select **Install → Enable now**. Remove surrounding quotation marks if you copy a Windows path manually. If your Mac browser expands the archive, use the online link above.

For DSH Web, open a terminal in the folder containing the `.tgz` and run the command for your system.

```powershell
dsh.cmd plugin --profile web add ("file:" + (Resolve-Path -LiteralPath ".\dsh-backstitch-0.1.6.tgz" -ErrorAction Stop).Path.Replace('\','/'))
```

```sh
dsh plugin --profile web add "file:$PWD/dsh-backstitch-0.1.6.tgz"
```

Finish running tasks before upgrading. Use **Update** when the market offers it. If DSH asks you to remove a previous URL or file installation, uninstall the earlier plugin before adding the new one. Your local records are stored separately. Quit and reopen DSH after upgrading. Use `⌘Q` on macOS or exit from the system tray on Windows.

[SHA-256 checksums](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.6/SHA256SUMS) · [All release files](https://github.com/ye-zi-ming/dsh-backstitch/releases/tag/v0.1.6)

</details>

<a name="features"></a>

## All features

| What would you like to do? | Where to go |
| --- | --- |
| [Spot a misunderstanding and rewrite a prompt](#help) | Completed reply → Help |
| [Enhance drafts, see scores and alerts, or choose a review model](#mode) | Model name → Paperclip mode |
| [Track weekly, monthly and yearly progress](#growth) | Settings → dsh-backstitch → Learning progress |
| [Try a different approach after repeated setbacks](#coach) | Reminder under the latest reply |
| [Reuse a practice or turn it into memory or a skill](#notes) | Review → My practices |
| [Check which approach saves work](#compare) | Compare |
| [Review 30-day totals, file changes, clarifications and approvals](#history) | More |
| [Manage local records, model access and reminders](#data) | Privacy, commands and configuration |

<a name="help"></a>

### Help · Review any turn

You said “Go ahead.” AI might change the whole spreadsheet when you meant to approve one sample row. Click **Help** to see what the model could infer, where the instructions could go wrong and what to say next time.

<div align="center">

<picture><source media="(max-width: 600px)" srcset="assets/repair-en-small.png">![An ambiguous go-ahead could apply to the whole sheet. The suggested follow-up limits the change to one row.](assets/repair-en.png)</picture>

</div>

Hover over an earlier reply or focus it with the keyboard. A review uses the conversation through the selected turn and saves automatically. Opening a saved review reuses it. **Help** in **Settings → dsh-backstitch → Review** targets the latest completed turn in your main chat.

- **AI rewrite** gives you a clearer way to express your intent. Use **Edit → Save** to revise it. **Copy** takes the text. **Copy and send** also sends it as a new message to the current conversation. Drafts, references and attachments stay in the composer.
- **When to speak** depends on what happens next. Add a missing fact, clarify an ambiguity, stop a risky action, wait for the agreed sample or verify a result. When waiting makes sense, the rewrite is labeled **For next time**.
- **Chance of success** appears under **See reasons for these scores**. The model estimates a high, medium or low chance of getting the original task right on the first attempt, with a reason. A clear request can still have a low chance of success when the model cannot access a required file.

<div align="center">

<picture><source media="(max-width: 600px)" srcset="assets/review-en-small.png">![A review recommends waiting for the sample and shows a rewrite, eight collaboration scores and a task success estimate.](assets/review-en.png)</picture>

</div>

<details>
<summary>Editing, sending and retrying a review</summary>

Close the card or press `Esc` inside it to keep the saved note. Before sending, the plugin checks the saved text, active conversation and permissions. If you switch chats, open a read-only chat or edit a record elsewhere, check the latest version first. If delivery is uncertain, look at the last message before retrying.

If a response is truncated or cannot be parsed, **Edit local draft** gives you a local example to adapt and save. You can use a complete suggestion even if the model left the scoring incomplete.

</details>

[Try the two-shop exercise](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#help)

<a name="mode"></a>

### Paperclip mode · Get help while you work

Click the **model name → Paperclip mode** in the composer. The mode starts off. A single click turns it on. All three options start enabled and remember your choices. Turning it off cancels queued analyses. **Help** remains available for a single turn. The same switch is in **Settings → dsh-backstitch → More**.

<div align="center">

![Paperclip mode settings for timely alerts, scores in chat, prompt enhancement and the analysis model.](assets/mode-en.png)

</div>

- **Timely alerts** flag a specific risk in your latest message. Choose **How to fix it** for a clarification you can send, or **Dismiss**. If another message would interrupt the task, the alert tells you when to speak up. An alert uses the same review request and may arrive after AI has begun the action.
- **Show scores in chat** puts a score below each completed reply. Click to see the evidence. You can also see when scoring is pending, lacks evidence, times out, or ends with an incomplete response. Missing scores never count as zero. **Help** and **Learning progress** still work with inline scores off.
- **Prompt enhancement** adds **Enhance** beside the model selector. Check the feedback on your initial wording. Edit, copy or apply the suggestion, or keep your original. You choose when to send.
- **Analysis model** follows the current chat by default. Select another model to review future messages. To connect a new service, add a provider or custom model API in DSH model settings, then refresh the list and save your choice.

<div align="center">

![Review the original score, read the feedback and edit the enhanced draft in a single preview.](assets/enhance-en.png)

</div>

**Track your own progress.** Previews stay out of the chart. When the next message in this chat matches the latest suggestion, Paperclip records the **Original draft** score once and **Help** opens that same review. If you edit before sending, your final wording is assessed instead. Missing scores never trigger automatic retries.

[Try the book club exercise](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#mode)

<a name="timing"></a>

## When to step in and when to wait

**Look at what AI is about to do.** If you've agreed on a one-row sample, wait for it. If AI is about to overwrite the original sheet, use the DSH stop control first. A Paperclip alert cannot stop a task for you.

| What you notice | Next step | Try this |
| --- | --- | --- |
| One missing fact would change the answer | **Add context** | “I need the ship date. Use the month and day.” |
| You've discussed a quote and a contract, and AI asks to proceed | **Clarify** | “Tell me which file and column you plan to change first.” |
| AI is preparing the agreed sample | **Wait** | Give it time. Check the date column once the sample appears. |
| You agreed to a preview and AI is about to overwrite the file | **Stop** | After stopping, say “Keep the original untouched. Show me just one row.” |
| AI says the job is done | **Verify** | “Show the old and new values side by side. Leave missing data blank.” |

### One more exercise · Proofreading changed the promise

You asked for typo fixes only. AI changed “We expect to deliver on Friday” to “We guarantee delivery on Friday”. Your instruction was clear. Change the way you check the work.

1. Click **Help** under that reply. Look for the change in the strength of the promise.
2. Before the next edit, ask AI to show its proposed changes. Try the message below.

```text
List only the typos, their locations and the suggested fixes.
Keep words like “expect” that express uncertainty.
Wait for my approval before editing the original.
```

3. **Check the result.** Can you point to an actual typo in every proposed change? Is “expect” still there? If so, you can finish here.

### Apply it to your own work

Use the lines that help with this task and replace the words in brackets.

```text
Turn [material] into [result] for [audience].
Show me [a small sample] first. Preserve [what must stay].
If [a fact is uncertain], please [leave it blank or ask].
I will check [an observable condition].
```

For a weekly update, try “Turn my meeting notes into three progress updates for my manager. Include an owner and deadline for each. Mark missing details as ‘To confirm’. Show me one example first.”

<a name="growth"></a>

## See how your skills change over time

1. Open **Plugins** on the left. Select **dsh-backstitch** and open **Settings**.
2. Under **Components**, click **dsh-backstitch ›**, outlined in blue.

<picture><source media="(max-width: 600px)" srcset="assets/first-config-en-small.png">![The plugin component in the details page, with its Running status on the right.](assets/first-config-en.png)</picture>

3. Choose the second tab, **Learning progress**.

<picture><source media="(max-width: 600px)" srcset="assets/first-progress-tab-en-small.png">![The four tabs in the plugin panel, with Learning progress selected.](assets/first-progress-tab-en.png)</picture>

You can reach the same page from **Settings → dsh-backstitch**. If you have just tried an exercise, look for that turn in **Score details**. Clicking the score in chat also shows the evidence.

To see whether your requests are getting more precise, choose **Wording**, keep the review model fixed and switch between **Week**, **Month** and **Year**. You can also view your total or any of the other seven skills.

<div align="center">

![Illustrative wording trend over 12 weeks. The 48 sample scores average 71.2 out of 100.](assets/progress-en.png)

</div>

*This example uses 48 simulated records, four per week. The other screenshots also use sample data.*

In the example, Wording fell from 81 in week eight to 72 in week nine. Open **Averages and sample counts by period**, then use **Score details** to revisit the original chats. Suppose several low scores came from saying “change that one” after discussing two files. Try one small habit next week. **Name the file and column you want changed.**

<details>
<summary><strong>Eight skills</strong> · How scores, trends and earlier reviews work</summary>

| Skill | Weight | Ask yourself |
| --- | ---: | --- |
| Intent | 20% | What result do I want AI to deliver? |
| Information | 15% | Given the conversation so far, what input is missing? |
| Logic | 15% | If requirements conflict, which takes priority? |
| Wording | 15% | Does “that one” identify exactly one thing? |
| Planning | 10% | Where would a small sample help? |
| Timing | 10% | Would another message change the next step? When should I speak up? |
| Feedback | 10% | How does the actual result differ from what I expected? |
| AI awareness | 5% | What can AI access, and what should I verify? |

Each applicable skill gets a whole-number score out of 100. The weighted average is rounded to one decimal place. If only Intent and Information apply and score 91 and 73, the total is `(91 × 20 + 73 × 15) ÷ 35 ≈ 83.3`. Skills you had no chance to use are skipped. A greeting can have a rewrite without a score.

The chart covers the last 12 weeks, 12 months or up to six years on your local calendar. Weeks begin on Monday. Each point averages only records scored on the selected skill. Empty periods leave gaps. Filter by review model and open a record for evidence, time, model and a link to the original chat when available.

Earlier five-part prompt scores and six-part collaboration scores have their own history. Choose **Reassess with new criteria** on an older turn. You can also retry a missing score, add an **AI rewrite** or choose **Estimate success**. Each requested addition makes one more call to the review model and stays with the original record.

</details>

<a name="coach"></a>

### When work stalls · Try a different approach

Repeated tool failures, another round of corrections or the same snag across chats in a project can trigger a local reminder. It might suggest showing a good example and a counterexample, trying one sample, retesting the same input or checking a different assumption.

<details>
<summary>When reminders appear, how to rate them and how to mute them</summary>

Possible triggers include three unresolved failures of the same tool in one turn, fixes or clarifications across two turns, changes to the same file after two deliveries, or errors in three turns. The chat window covers the last six turns within 24 hours. Project reminders look back seven days across at least two chats and three distinct turns. Cancellations, explicit approval denials and ordinary empty searches are excluded. Reminders have a cooldown and can be muted for 24 hours.

Choose **Copy to try**. If you continue the chat within 24 hours, the next turn asks once how it went. Check the original suggestion, choose **Helped · save practice**, **Try another way** or **Did not try**. A short-lived **Undo** lets you reverse feedback or a mute. Helpful practices may be suggested again in similar situations.

</details>

<a name="notes"></a>

### My practices · Keep the wording that worked

**Review → My practices** holds AI reviews and handwritten notes. Use **Write it myself** for a quick sentence or **Full review** for context, category and outcome. Mark a practice **To try**, **Helped** or **Needs work**. Find recent ones through **··· → Reuse practice** beside the latest reply.

- **Save as memory** for a recurring preference such as “Show me a sample before a batch update.”
- **Create skill** for a repeatable workflow such as checking headers, testing a row, validating dates and then processing the batch.

<details>
<summary>Editing, deleting and exporting practices</summary>

Use **All reviews** to edit notes and change decisions. You can undo a new note or delete an existing one. The original chat, saved trial instructions and exported files remain available. Quick reuse offers up to ten recently updated practices, excluding those marked **Needs work**.

Choose a project or global scope and edit the text. Use **Preview file** to check the path and contents before **Confirm write**. Previews expire after five minutes. Memory appends a rule to the project's `AGENTS.local.md` or global `$DSH_HOME/AGENTS.md` with duplicate checks. Skills are created under `.dsh/skills/<name>/SKILL.md` in a project or `$DSH_HOME/skills/<name>/SKILL.md` globally. Choose a new name if one already exists. Check the result in a new chat.

</details>

<a name="compare"></a>

### Compare · Did asking for one row actually help?

Open a saved practice and choose **Try this practice**, or start from **··· → Try a practice** on the latest turn. Choose **Record outcome** after checking the work. **Compare** also lets you log a completed task.

In this simulation, five comparable spreadsheets were checked for each approach. The usual approach passed twice on the first try and needed two manual fixes. Asking for a sample first produced four first passes and zero manual fixes.

<details>
<summary>See the comparison and how outcomes are counted</summary>

<div align="center">

![Simulated results for two approaches, with 2 of 5 and 4 of 5 first passes.](assets/compare-en.png)

</div>

Trials are grouped by task type, model and task label. Different versions of an instruction are counted separately. Check by inspection, sample comparison or tests. Record a first pass, a pass after guidance, a manual fix or unfinished work. You can complete an unchecked entry later. A plan, copy or send action alone does not count as a pass.

With a model label and at least three checked tasks per approach, the plugin shows percentage-point differences in first-pass and manual-fix rates. It flags mixed checks. Open the entries to review obstacles, notes and sources, edit or delete a trial, or try an approach again. Repeated obstacles such as missed requirements, guesses or missing verification can prompt a suggestion for your next trial.

</details>

<a name="history"></a>

### Statistics and approvals · Find recurring rework

**More** contains **30-day summary**, **Signals** and **Approvals**. Click a count to inspect the records and return to the original chat.

<details>
<summary>30-day comparisons, 12-week trends, confirmations and approval details</summary>

- **30-day summary** compares your fixes, clarifications, notes and helpful practices with the prior 30 days. Fixes and clarifications count distinct turns in each chat. Multiple files fixed in one turn count as one fix. Repeated decisions within a month can prompt a suggestion.
- **Signals** shows a 12-week trend, frequently changed files and recent events. The plugin compares fingerprints of files AI wrote with later file contents and looks for repeated explanations. Automatic formatting can also change a file. In **Review**, confirm whether a change was a manual fix, clarification, normal iteration or automated edit. You can skip or change a decision.
- **Approvals** can be filtered by workspace, user environment or system scope. Review weekly approvals, global installs and denials. Inspect the request, redacted command, policy, decision, tool result and related file changes. The plugin records approval and execution separately. DSH handles approval decisions.

</details>

<a name="data"></a>

### Models and privacy

To change the model for reviews, click **Model name → Paperclip mode → Analysis model** or open **dsh-backstitch → More → Analysis model**. Select a connected text model and save. Your chat model stays the same.

| What you do | What happens |
| --- | --- |
| Open Help for the first time on a turn | The review model receives relevant recent messages through that turn. Opening a saved review reuses it. |
| Switch on Paperclip mode | New text messages trigger reviews. Hiding inline scores leaves these requests on. |
| Choose Enhance | Only the current plain-text draft is sent, up to 2,000 UTF-16 code units. No chat history or attachments are included. |
| Send the suggestion unchanged as your next message | The original review is reused. Enhancement and regular chat can still cost credits. Switching off the mode, changing workspaces, ending the session or restarting clears this temporary match. |
| Retry after a timeout or truncated output | You can use Help to retry. It may cost credits. There are no automatic retries. |
| Open saved scores, view trends or write your own notes | Paperclip uses local records. Turn the mode off and choose **Write it myself** to keep notes locally. |

Where supported, extended reasoning is turned off for the plugin's own calls. Enhancement leaves drafts containing code blocks, commands, references or detected sensitive content alone.

<details>
<summary>What gets sent, storage, commands and configuration</summary>

Up to eight user and assistant messages are included, limited to 1,000 UTF-16 code units each and 5,000 in total. Redaction is best effort. Sensitive details can remain in the text. Tool events, reasoning, system instructions and attachment blocks are excluded. Use the DSH host machine for manual AI analysis, model changes and exports.

| DSH command | Purpose |
| --- | --- |
| `/backstitch` | Summarize signals, reviewed turns and feedback over 30 days |
| `/backstitch consents` | See the approval summary |
| `/backstitch path` | Locate your local records |
| `/backstitch help` | List commands |

Files are created under `<profile>/backstitch/rework-ledger/`. Reviews and scores live in `reviews.json`, trials in `trials.json`, model and mode preferences in `review-model.json`, reminders in `reminders.json`, signals in `events.jsonl` and approvals in `consents.jsonl`. These local files are plain text and remain after uninstall. Approval records are retained for 90 days by default. Reminders use the past seven days. Back up damaged files before attempting recovery.

Configure the existing plugin entry. For example, the following settings keep chat reminders on.

```yaml
- id: backstitch
  name: dsh-backstitch
  config:
    enabled: true
    reminders: true      # chat reminders
    monthlyCap: 3        # monthly suggestion categories, 0 disables
    maxBytes: 5242880    # maximum file size for fingerprinting
    retentionDays: 90    # approval retention only
    ignore:
      - '**/*.snap'
      - 'tmp/**'
```

</details>

## License

© 2026 [Zi-Ming Ye](https://github.com/ye-zi-ming). Personal use, internal deployment and paid client work are permitted. External distribution, resale and integration of the plugin are prohibited. [Proprietary license](LICENSE) · [Report an issue](https://github.com/ye-zi-ming/dsh-backstitch/issues)
