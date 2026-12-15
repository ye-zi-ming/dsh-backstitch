# dsh-backstitch

**For personal, non-commercial use only.** Organizations, teams and commercial users need separate prior written authorization. Read the [proprietary license](LICENSE) before installing.

[中文](README.md) · [ye-zi-ming/dsh-backstitch](https://github.com/ye-zi-ming/dsh-backstitch) · `0.1.2`

When you keep correcting a reply, fixing files yourself or running into errors, dsh-backstitch suggests one change you can try in DeepSeek Harness (DSH). For example, ask for one example row before processing a whole spreadsheet. Check comparable tasks the same way to see which approach works for you and your model.

## Install

Compatibility ranges are DSH `^0.3.0-rc.2` and Node.js `^22.19.0 || >=24.0.0`. Desktop and Web use separate profiles. Install in the one you use. Each profile keeps its own journal.

- **Desktop** — In the DSH plugin manager, choose the option to add a plugin and use the [dsh-backstitch-0.1.2.tgz download link](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.2/dsh-backstitch-0.1.2.tgz). Enable it and open **Settings → dsh-backstitch**.
- **Web** — Run this command on the computer hosting DSH. Start or restart DSH with the `web` profile, then refresh the page.

```sh
dsh plugin --profile web add https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.2/dsh-backstitch-0.1.2.tgz
```

Use DSH on the host machine for AI reviews, model selection and exports. After an upgrade, fully quit and reopen DSH so the interface and service use the same version.

## Your first note

1. Find a completed reply and select **Add note** beside the copy and rating buttons. Hover over an older reply or focus it with the keyboard. On narrow screens, look for the pen icon. Replies without a native toolbar keep an inline **＋ Add note** action.
2. Choose **Review with AI** for one suggested change and a prompt you can reuse. Or choose **Write it myself**, type a sentence and choose **Save practice**. You can switch between **Full review** and **Back to quick note** without losing your draft.
3. Once saved, choose **Close** at the lower right. `Esc` works when the card has focus. If an undo confirmation is open, `Esc` cancels it first. Your note stays in **Settings → dsh-backstitch → My practices**. Closing sends no message and creates no memory or skill.

![dsh-backstitch review with a suggested change, a reusable prompt and a Close button](https://raw.githubusercontent.com/ye-zi-ming/dsh-backstitch/main/assets/01-review.png)

**＋ Add note** in Settings uses the last completed turn of the active main chat. Without a confirmed turn, you can write and copy a standalone note. Sending stays disabled. Choosing AI again for the same turn reopens the saved entry without another model call.

### Copy, send or edit

- **Copy** takes only the prompt, preserving line breaks. Choose **Edit → Save** to revise it first.
- **Copy and send** appends the same prompt to the original chat as one new user message. Your chat model handles it and may charge for the request. The composer keeps its draft, references and attachments. Sending is disabled for a different, ambiguous or read-only chat.
- A failed copy stops the send. If the entry changed, check the updated wording. If delivery is uncertain, check the chat first. dsh-backstitch never resends automatically.
- For a new note, use **Undo → Confirm undo**. For an older entry, use **Delete review → Confirm deletion**. Removing a note leaves sent messages, trial records and exported files intact.

If an older service is still running after an update, clicking Copy or Copy and send may temporarily read up to 10 recently saved, reusable practices to check the current note. If the check fails, the action stops. Fully restart DSH before trying again.

### Use a separate review model

Open **Add note → Review model → Change** or **Settings → dsh-backstitch → More → Review model**. Select a model and choose **Save review model**. The default follows the current chat. Changing it affects only new reviews and leaves your chat model unchanged.

For additional providers, open **DSH Settings → Models → Add provider** or configure a custom model API, then **Refresh list** in dsh-backstitch. DSH manages credentials and endpoints. If the selected model is unavailable or the chat model cannot be confirmed, select a different model or write manually.

**Privacy.** Automatic suggestions run locally. Choosing AI review sends up to eight recent user and assistant messages through the selected turn to the review model. Each message is limited to 1,000 UTF-16 code units, with 5,000 total. Later turns, tool events, reasoning, injected instructions and attachment blocks are excluded. Redaction is best effort. Cloud processing may incur charges. Use manual notes for sensitive material.

dsh-backstitch prepares one local suggestion based on the turn and asks the selected model to tailor it to the conversation. Small models may repeat the draft or misunderstand the task. Check the prompt before sending. An incomplete or truncated response is never saved automatically or retried. Use **Edit local draft** to adapt and save the suggestion yourself.

## When work stalls

If a model repeatedly swaps the month and day, dsh-backstitch may suggest asking for a concrete example.

> Show the two possible date formats with one example output each. Let me choose before editing.

**Copy to try** lets you edit and send the wording yourself. dsh-backstitch asks once on the next turn of the same conversation within 24 hours. Use **Show the previous prompt** to check the suggestion.

- **Helped · save practice** keeps it in your journal. Selecting **Helped** again for a reused practice keeps one entry.
- **Try another way** changes the suggestion. **Did not try** ends the follow-up without counting a success.
- You can mute reminders for 24 hours. A temporary **Undo** action lets you reverse feedback or a mute.

An error can come from inputs, dependencies or permissions. dsh-backstitch suggests what to check and does not score you or the model.

## Review your decisions

**Settings → dsh-backstitch** shows one pending signal at a time. Choose **I fixed it**, **Normal change**, **Automated edit** or **Skip**. Use **Change decision** immediately, or return to **All reviews** later. For approvals, select **View approval details** to check the action and scope first.

The last 30 days count confirmed fixes and clarifications separately by chat and turn, using the first observation time. Four files fixed in one turn count once. Select a count for evidence. Manual and AI notes count by first save. Helpful feedback counts on the date you gave it. Tip feedback does not add a second personal note. Unknown historical dates stay separate.

**More** compares the preceding 30 days and shows 12 weeks of raw signals and a separate approvals ledger. The weekly system count opens matching grants since Monday at local midnight. **Show all** restores the retained history. Approvals, tool results and coincident file changes are separate observations.

## Compare approaches

Expand a note in **My practices** and choose **Try this practice**, or choose **··· → Try a practice** on the latest reply. Use **Record outcome** when done. **Compare** also lets you log completed tasks. Copying, sending and planning do not count as checking a task.

Keep task type, model label, task label and checks consistent. Record your usual approach as a baseline. First-pass and self-fix rates use checked tasks only. Percentage-point differences require a model label and at least three checked tasks per approach. Mixed checks are flagged. Task difficulty and which results you log can affect comparisons.

The screenshots show an isolated local conversation and illustrative comparison data. The figures demonstrate how to read the chart and do not predict results.

## Share a practice with your agent

Most notes can stay private. For a reusable prompt, choose **Save as memory** for a stable preference or **Create skill** for a procedure with a trigger, steps and checks.

Select the project or all DSH projects, edit the content and choose **Preview file**. Check the destination and full text before **Confirm write**. Reflections, approvals and trial statistics are excluded by default. The model may read exported files, and project files may enter version control.

## Commands

```text
/backstitch            signals, confirmed turns, notes, feedback and pending counts
/backstitch consents   approval history summary
/backstitch path       absolute path to events.jsonl
/backstitch help       command usage
```

## Configuration and local files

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

## Copyright and licensing

Copyright © 2026 [Zi-Ming Ye (@ye-zi-ming)](https://github.com/ye-zi-ming). All rights reserved.

Individuals may use and back up the plugin on devices they control for personal, non-commercial purposes. Work for employers or clients, redistribution, resale and product integration require prior written authorization. Your rights in notes, prompts and exports remain unchanged. See [LICENSE](LICENSE) for the terms and statutory exceptions.
