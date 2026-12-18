<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/cover-en-small.png">
    <img src="assets/cover-en.png" width="100%" alt="dsh-backstitch · 回形针 — AI keeps evolving. Keep it up!">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/dsh-backstitch-0.1.4.tgz"><img alt="Download for macOS (.tgz)" src="assets/mac.svg" width="130"></a>
  <a href="https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/dsh-backstitch-0.1.4-Windows.zip"><img alt="Download for Windows (.zip)" src="assets/windows.svg" width="136"></a>
</p>

<p align="center"><a href="https://github.com/ye-zi-ming/dsh-backstitch/releases/tag/v0.1.4">v0.1.4</a>　·　<a href="#install">Install</a>　·　<a href="README.md">简体中文</a></p>

**You say “Go ahead.” Did you just approve one sample row or the whole spreadsheet?**

dsh-backstitch is a coach for working with AI in DeepSeek Harness (DSH). It spots different ways your message could be read, offers a clearer version, and helps you decide when to step in and when to wait.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/repair-en-small.png">
    <img src="assets/repair-en.png" width="715" alt="An ambiguous go-ahead could apply to the whole sheet. The suggested follow-up limits the change to one row.">
  </picture>
</p>

<a name="install"></a>

## Install in DSH

In the desktop app, open **Plugins → Add plugin**. Pick your download and copy the installation path.

| Platform | After downloading |
| --- | --- |
| [macOS · Plugin package](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/dsh-backstitch-0.1.4.tgz) | Keep the `.tgz` intact. Select it in Finder and press `⌥⌘C` to copy its full path. |
| [Windows · Offline kit](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/dsh-backstitch-0.1.4-Windows.zip) | Right-click the ZIP, select **Extract All**, open `START.html` and choose **Copy address**. Keep the `.tgz` inside. |

Paste the path into **Package name or address**. Select **Install → Enable now**. If you’re upgrading, finish any running tasks, then quit and reopen DSH.

<details>
<summary>Direct installation link, DSH Web and checksums</summary>

You can paste this link directly into **Package name or address**. This also works if your browser automatically unpacked the download.

```text
https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/dsh-backstitch-0.1.4.tgz
```

For DSH Web, open a terminal on the computer running DSH. From the folder containing the `.tgz`, run the command for your system.

**Windows PowerShell**

```powershell
dsh.cmd plugin --profile web add ("file:" + (Resolve-Path -LiteralPath ".\dsh-backstitch-0.1.4.tgz" -ErrorAction Stop).Path.Replace('\','/'))
```

**macOS / Linux**

```sh
dsh plugin --profile web add "file:$PWD/dsh-backstitch-0.1.4.tgz"
```

Restart DSH with the `web` profile and refresh the page. Desktop and Web use separate installations and records. The plugin targets DSH `^0.3.0-rc.2` and Node.js `^22.19.0 || >=24.0.0`. The desktop app includes its runtime.

[SHA-256 checksums](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.4/SHA256SUMS) · [All release files](https://github.com/ye-zi-ming/dsh-backstitch/releases/tag/v0.1.4)

</details>

## Start with Help

Click **Help** beside the copy and rating buttons on any completed reply. See how AI might read your message and try the **AI rewrite**. Choose **Copy** to edit it elsewhere, or **Copy and send** to post it as a new message in the current chat.

Suppose AI has mixed up the quote date and the delivery date. Give it **the correction, the scope and a stopping point** in one message.

> Use the quote date from the original sheet. Show me the first row before and after the change. Wait for my approval before editing the remaining rows.

Now you can wait. Check the date when the sample arrives. If AI starts changing the whole sheet, step in right away.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/review-en-small.png">
    <img src="assets/review-en.png" width="677" alt="A review recommends waiting for the sample and shows a rewrite, eight collaboration scores and a task success estimate.">
  </picture>
</p>

*The screenshots use sample conversations and scores.*

**Collaboration this turn** looks at how you communicated. **Chance of success** estimates whether the original request will work on the first try. Even a clear request can have a low chance of success when the model lacks access to the spreadsheet.

## Get help as you work

Click the **model name → Paperclip mode** in the composer. Once enabled, it reviews each new text message you send. If a phrase is ambiguous, conflicts with an earlier instruction or could derail ongoing work, a short alert appears above the composer. Choose **How to fix it** and decide whether to send the suggested follow-up.

<p align="center"><img src="assets/mode-en.png" width="260" alt="Paperclip mode settings for timely alerts, scores in chat and the analysis model."></p>

Paperclip mode starts off. Click its name to change the analysis model or hide scores in chat. **Help** also works on its own.

## See what’s improving

Open **Settings → dsh-backstitch** and start with a question.

| Question | Where to look |
| --- | --- |
| Am I getting clearer? | **Learning progress** shows weekly, monthly and yearly trends. Filter by analysis model and open any score to see the evidence. |
| Does checking a sample save me work? | **Compare** tracks first-pass results and manual fixes on similar tasks you verified against the same criteria. |
| Where’s that prompt that worked? | **Review → My practices** keeps your rewrites. Save a lasting preference as memory or turn a repeatable procedure into a skill. |

<details>
<summary>How scoring and older reviews work</summary>

Intent carries 20%. Information, logic and wording carry 15% each. Planning, timing and feedback carry 10% each. AI awareness carries 5%. Each skill is scored out of 100. Only applicable skills count toward the weighted total. Casual greetings can have a rewrite without a score.

The analysis model estimates a high, medium or low chance of success based on task difficulty, available information and practical constraints. Check the actual result yourself. Older scores remain available. You can reassess a turn or add a missing rewrite or estimate. Each of these actions makes one model request.

</details>

<details>
<summary>Where does my data go? When is the model called?</summary>

When you request a new **Help** review or send a message with **Paperclip mode** on, the selected analysis model receives up to eight recent messages ending at that point in the conversation. Redaction is best effort. Cloud providers may charge for the request. Alerts can arrive after AI has started work.

Your notes are stored in plain text under `backstitch/rework-ledger/` in your local DSH profile. They remain after uninstalling. For manual notes, turn off Paperclip mode and choose **Write it myself**. Local counts of repeat failures and rework run without a model call.

Use `/backstitch path` in DSH to locate your data. Memory and skill exports require a preview and confirmation.

</details>

## License

© 2026 [Zi-Ming Ye](https://github.com/ye-zi-ming). Personal use, internal deployment and paid client work are permitted. External distribution, resale and integration of the plugin are prohibited. [Proprietary license](LICENSE) · [Report an issue](https://github.com/ye-zi-ming/dsh-backstitch/issues)
