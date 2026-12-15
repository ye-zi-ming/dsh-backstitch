<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="assets/cover-en-small.png">
  <img width="100%" src="assets/cover-en.png" alt="dsh-backstitch · 回形针 — AI keeps evolving. Are you keeping up?">
</picture>
</p>

<p align="center">
  <a href="https://github.com/ye-zi-ming/dsh-backstitch/releases/tag/v0.1.3"><img src="assets/get-en.svg" alt="Get plugin" width="110" height="32"></a>
  <a href="#install"><img src="assets/guide-en.svg" alt="Install" width="86" height="32"></a>
  <a href="README.md"><img src="assets/to-zh.svg" alt="简体中文" width="100" height="32"></a>
</p>

<p align="center"><strong>Get more from the model you already use.</strong><br>同一个模型，换一种配合方式。</p>

You probably remember the last time you switched models. How many times last week did you type “Still wrong” and finish the job yourself?

**dsh-backstitch tracks how you work with AI.** This DeepSeek Harness plugin helps you see which requirements you keep repeating and which jobs you finish by hand. It can suggest a clearer question, a smaller task or a check to agree on up front. Try it with the same model next time and see if it saves a round of rework.

## Three tries. The same date.

Imagine you need to standardize dates across 200 spreadsheets. You ask for a sample, but the model keeps returning the same date. The plugin suggests asking it to show both interpretations.

<p align="center">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/example-en-dark-small.png">
  <source media="(max-width: 600px)" srcset="assets/example-en-small.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/example-en-dark.png">
  <img width="100%" src="assets/example-en.png" alt="In the same chat, “Still wrong” produces the same date again. Asking for one sample per interpretation produces two formats to choose from.">
</picture>
</p>

**You changed the job you gave the model.** Pick the right format for one row before handing over 200 spreadsheets.

<details>
<summary><strong>See the original chat</strong> · Two turns with the same Qwen3 4B Instruct model</summary>

The task was simulated in an isolated local session. The replies and suggestions are real. No spreadsheets were processed. The examples above are translated from this conversation in Chinese.

**First, the model repeats itself.** After several corrections, the plugin suggests a different question.

![A suggestion below the repeated date with a Copy to try action](assets/02-reminder.png)

**Next, you get two formats to choose from.** Tell the plugin whether it helped, try a different approach or skip the follow-up.

![The next answer offers two choices and a one-time follow-up](assets/03-followup.png)

</details>

## Change one habit

| When this happens | Try asking |
| --- | --- |
| **You keep rephrasing the goal** | “Show me one result that meets the brief and one near miss. What makes them different?” |
| **One fix breaks something else** | “Edit one sheet. List the columns you changed. Wait for my OK before doing the rest.” |
| **A feature disappears after a merge** | “Rerun all the tests from phase one. List any that failed or didn’t run.” |

If trouble repeats in a chat or project, a suggestion may appear below the latest reply. **Copy to try** only copies the text. Continue the same chat within 24 hours and the plugin will ask once, on the next turn, whether it helped. You can mute suggestions for 24 hours.

<details>
<summary>Give feedback, try another approach or undo a mute</summary>

Use **Show the previous prompt** to check what was suggested. Your edits stay in the chat.

- **Helped · save practice** keeps it in your journal. Selecting **Helped** again for a reused practice keeps one entry.
- **Try another way** changes the suggestion. **Did not try** ends the follow-up without counting a success.
- You can mute reminders for 24 hours. A temporary **Undo** action lets you reverse feedback or a mute.

An error can come from inputs, dependencies or permissions. dsh-backstitch suggests what to check and does not score you or the model.

</details>

## Keep a turn with a tap

1. On any completed reply, choose **Add note** beside the copy and rating buttons. Hover or focus an older reply to see it. On small screens, look for the pen.
2. Choose **Review with AI** for a practical change and a prompt you can reuse. Prefer your own words? Choose **Write it myself**.
3. Once the note is saved, choose **Close**. Find it later in **Settings → dsh-backstitch → My practices**.

![A saved review in DSH with a suggestion, reusable prompt and Close button. Illustrative exchange with a demo model.](assets/01-review-en.png)

*The English interface is shown with a simulated conversation.*

**Copy** gives you time to edit. **Copy and send** immediately adds the prompt to the original chat as a new message and may incur model charges. Drafts, references and attachments stay in the composer.

<details>
<summary>Edit, undo or delete a note, or turn a practice into memory or a skill</summary>

**＋ Add note** in Settings uses the last completed turn of the active main chat. Without a confirmed turn, you can write and copy a standalone note. Sending stays disabled. Choosing AI again for the same turn reopens the saved entry without another model call.

- **Copy** takes only the prompt, preserving line breaks. Choose **Edit → Save** to revise it first.
- **Copy and send** appends the same prompt to the original chat as one new user message. Your chat model handles it and may charge for the request. The composer keeps its draft, references and attachments. Sending is disabled for a different, ambiguous or read-only chat.
- A failed copy stops the send. If the entry changed, check the updated wording. If delivery is uncertain, check the chat first. dsh-backstitch never resends automatically.
- For a new note, use **Undo → Confirm undo**. For an older entry, use **Delete review → Confirm deletion**. Removing a note leaves sent messages, trial records and exported files intact.

If an older service is still running after an update, clicking Copy or Copy and send may temporarily read up to 10 recently saved, reusable practices to check the current note. If the check fails, the action stops. Fully restart DSH before trying again.

Most notes can stay private. For a reusable prompt, choose **Save as memory** for a stable preference or **Create skill** for a procedure with a trigger, steps and checks.

Select the project or all DSH projects, edit the content and choose **Preview file**. Check the destination and full text before **Confirm write**. Reflections, approvals and trial statistics are excluded by default. The model may read exported files, and project files may enter version control.

</details>

## Did the change actually help?

Open **Settings → dsh-backstitch** to see how many turns in the last 30 days needed a manual fix or a clarification. Select a count to see the evidence. Fixing four files in one turn still counts as one turn.

Want to find out whether asking for a sample is worth keeping? Open a note in **My practices** and choose **Try this practice**. Keep the model and checks the same on comparable tasks. Record the outcomes and open **Compare** to see which approach passed more often on the first try.

<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="assets/practice-en-small.svg">
  <img width="100%" src="assets/practice-en.svg" alt="Illustrative data, five checked tasks per approach. Usual practice had one first pass and two manual fixes. Asking for a sample first had three first passes and one manual fix.">
</picture>
</p>

These numbers are examples. The question for your own work is whether you still had to step in.

<details>
<summary><strong>Read a sample comparison</strong> · First-pass results and manual fixes</summary>

**The numbers in this screenshot are illustrative.** They show how to read the comparison and cannot predict your results.

![An example comparing a usual approach with asking for a sample first. Illustrative data.](assets/05-compare-en.png)

Expand a note in **My practices** and choose **Try this practice**, or choose **··· → Try a practice** on the latest reply. Use **Record outcome** when done. **Compare** also lets you log completed tasks. Copying, sending and planning do not count as checking a task.

Keep task type, model label, task label and checks consistent. Record your usual approach as a baseline. First-pass and self-fix rates use checked tasks only. Percentage-point differences require a model label and at least three checked tasks per approach. Mixed checks are flagged. Task difficulty and which results you log can affect comparisons.

</details>

<details>
<summary>Find previous notes, confirm file changes or review approvals</summary>

![A saved practice with a link to the source chat and feedback on a trial](assets/04-experience-en.png)

**Settings → dsh-backstitch** shows one pending signal at a time. Choose **I fixed it**, **Normal change**, **Automated edit** or **Skip**. Use **Change decision** immediately, or return to **All reviews** later. For approvals, select **View approval details** to check the action and scope first.

The last 30 days count confirmed fixes and clarifications separately by chat and turn, using the first observation time. Four files fixed in one turn count once. Select a count for evidence. Manual and AI notes count by first save. Helpful feedback counts on the date you gave it. Tip feedback does not add a second personal note. Unknown historical dates stay separate.

**More** compares the preceding 30 days and shows 12 weeks of raw signals and a separate approvals ledger. The weekly system count opens matching grants since Monday at local midnight. **Show all** restores the retained history. Approvals, tool results and coincident file changes are separate observations.

</details>

<a name="install"></a>

## Installation

**v0.1.3** · [Plugin (.tgz)](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3.tgz) · [Windows offline kit (.zip)](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3-Windows.zip) · [Checksums](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/SHA256SUMS) · [License](LICENSE)

On Windows 11 ARM64, we verified installation and note retrieval in DSH Web. Desktop and Web each use their own profile and journal.

**Windows and macOS Desktop**

1. Open **Plugins → Add plugin** in DSH. Paste the URL below into **Package name or address**.
2. Choose **Install**. When it finishes, choose **Enable now**.
3. Open **Settings → dsh-backstitch**. After a reply finishes, look for **Add note** beside Copy.

```text
https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3.tgz
```

<details>
<summary><strong>Slow download on Windows? Installing from a local file?</strong></summary>

**Download** · Extract the entire [Windows offline kit](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3-Windows.zip) into a permanent folder. Open `START.html`, choose **Copy address** and paste it into **Package name or address** in DSH. Keep the `.tgz` intact.

**Verify** · Open PowerShell in the folder containing the package. Compare its digest with [SHA256SUMS for v0.1.3](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/SHA256SUMS). For other versions, use the corresponding filename and checksum. Stop if the hashes differ.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\dsh-backstitch-0.1.3.tgz
```

**Install locally** · Keep the package in a permanent folder. Paste its full path without surrounding quotes into **Package name or address**, for example `D:\DSH plugins\dsh-backstitch-0.1.3.tgz`. Changing the npm registry generally won’t help with a direct GitHub download.

**Upgrades** · Let current tasks finish. Quit DSH from the [Windows system tray](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/desktop/README.md) or use `⌘Q` on macOS, then reopen it. Desktop and Web keep separate profiles and journals.

</details>

<details>
<summary><strong>Install for Web</strong> · Windows PowerShell, macOS and Linux</summary>

Run the matching command on the computer hosting DSH. If Windows cannot find `dsh.cmd`, register the dsh command in Desktop or install the DSH CLI. Then open a new terminal.

Windows PowerShell

```powershell
dsh.cmd plugin --profile web add https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3.tgz
```

macOS or Linux

```sh
dsh plugin --profile web add https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.3/dsh-backstitch-0.1.3.tgz
```

Restart the service with the `web` profile and refresh the page.

</details>

The plugin targets DSH `^0.3.0-rc.2` and Node.js `^22.19.0 || >=24.0.0`. Desktop includes its own runtime. For a standalone DSH CLI, check the host requirements too. For example, `@deepseek-ai/dsh@0.3.0-rc.2` requires Node.js `^24.22.3 || >=26.13.1`.

## Models and privacy

Reminders run locally. **Review with AI** sends the selected model a recent excerpt ending at the chosen turn. Charges may apply. **For sensitive work, choose Write it myself.** Redaction can miss names, paths with spaces and network shares. Local records are plain text and remain after you uninstall the plugin.

<details>
<summary>Change the review model, check what gets sent or handle incomplete replies</summary>

Use DSH on the host machine for AI reviews, model selection and exports.

Open **Add note → Review model → Change** or **Settings → dsh-backstitch → More → Review model**. Select a model and choose **Save review model**. The default follows the current chat. Changing it affects only new reviews and leaves your chat model unchanged.

For additional providers, open **DSH Settings → Models → Add provider** or configure a custom model API, then **Refresh list** in dsh-backstitch. DSH manages credentials and endpoints. If the selected model is unavailable or the chat model cannot be confirmed, select a different model or write manually.

**Privacy.** Automatic suggestions run locally. Choosing AI review sends up to eight recent user and assistant messages through the selected turn to the review model. Each message is limited to 1,000 UTF-16 code units, with 5,000 total. Later turns, tool events, reasoning, injected instructions and attachment blocks are excluded. Redaction is best effort. Cloud processing may incur charges. Use manual notes for sensitive material.

dsh-backstitch prepares one local suggestion based on the turn and asks the selected model to tailor it to the conversation. Small models may repeat the draft or misunderstand the task. Check the prompt before sending. An incomplete or truncated response is never saved automatically or retried. Use **Edit local draft** to adapt and save the suggestion yourself.

</details>

<details>
<summary>Commands, configuration and local files</summary>

```text
/backstitch            signals, confirmed turns, notes, feedback and pending counts
/backstitch consents   approval history summary
/backstitch path       absolute path to events.jsonl
/backstitch help       command usage
```

### Configuration and local files

Configure the existing `backstitch` entry in your DSH installation. Avoid loading a second instance.

```yaml
- id: backstitch
  name: dsh-backstitch
  config:
    enabled: true
    reminders: true      # in-chat prompts
    monthlyCap: 3        # monthly suggestion categories, 0 disables
    maxBytes: 5242880    # maximum file size for hashing
    retentionDays: 90    # approval retention only
    ignore:
      - '**/*.snap'
      - 'tmp/**'
```

Files are created as needed under `<profile>/backstitch/rework-ledger/`, typically `~/.dsh/profiles/desktop/backstitch/rework-ledger/` for the desktop profile.

| File | Contents | Retention |
| --- | --- | --- |
| `events.jsonl` | Hashes, paths, message IDs and matching tokens | Append-only |
| `consents.jsonl` | Decisions, redacted commands or targets, scope and execution evidence | 90 days by default, checked at load and hourly |
| `reviews.json` | Judgments, reflections, practices and outcomes | Editable, kept until deleted even after an approval expires |
| `trials.json` | Task labels, model, instruction copies and checked results | Editable, independent of the source review |
| `review-model.json` | Provider and model IDs or follow mode, plus a revision | Created on save, no credentials |
| `reminders.json` | Error counts, muted scopes and feedback | Up to 500 entries, seven-day lookup, trimmed on write |

Files are plain text and survive uninstall. Paths and notes may contain personal information. Automatic reminders never call a model.

This edition contains prebuilt host and client bundles. Installation runs no build scripts. Keep the included license.

</details>

## License

The [proprietary license](LICENSE) allows personal use and internal deployment across an organization. You can use the plugin on paid assignments and deliver your work to clients. External distribution, resale and integration of the plugin into other products or services are prohibited.

© 2026 [Zi-Ming Ye](https://github.com/ye-zi-ming)　·　[简体中文](README.md)　·　[Releases](https://github.com/ye-zi-ming/dsh-backstitch/releases)
