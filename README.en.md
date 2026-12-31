<div align="center">

<picture><source media="(max-width: 600px)" srcset="assets/cover-en-small.png">![dsh-backstitch · AI keeps evolving. Keep it up!](assets/cover-en.png)</picture>

[Install](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#install) · [Try it](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#help) · [Progress](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#growth) · [Guide](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md) · [中文](README.md)

</div>

## AI misunderstood you. What should you say next?

You wanted to know **when the order ships**. You asked for a column called “Date”. The table looks great, but every entry is a **quote date**.

**Paperclip** (`dsh-backstitch`) is a coaching plugin for DeepSeek Harness (DSH). It shows you where AI might have gone off track, suggests a follow-up you can send, and gives you something concrete to check. Over time you can see which habits help you get better results.

| What are you trying to do? | Start here |
| --- | --- |
| Figure out why an answer looks wrong | Click [Help](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#help) under that reply to review just one turn |
| Make a request clearer before sending | Turn on [Paperclip mode](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#mode) and click **Enhance** |
| See which habits are changing | Open [Learning progress](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#growth) to revisit scores and conversations |

<a name="install"></a>

## Install in DSH

**Missing Help after a DSH 0.4 upgrade?** Update to **v0.1.6**. This release restores coaching reminders above the message box and keeps DSH 0.3 support. If the market still shows an older version, use the address below. Finish any active tasks before fully quitting and reopening DSH.

**New to DSH?** [Get DeepSeek Harness for Windows or macOS](https://www.deepseek.com/en/download/). Open the desktop app and check that you can send a message and receive a reply. If Paperclip is already installed, [skip to the first exercise](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#help).

1. In the DSH desktop app, click **Plugins** on the left, then **Add plugin** at the top right.
2. Copy the entire line below into the field at the top of the dialog. The same link works on Windows and Mac. You can also right-click or press and hold the [install link](https://github.com/ye-zi-ming/dsh-backstitch/releases/latest/download/dsh-backstitch.tgz) and choose Copy link.

```text
https://github.com/ye-zi-ming/dsh-backstitch/releases/latest/download/dsh-backstitch.tgz
```

3. Check the source, then choose **Install → Enable now**. Select **dsh-backstitch** in the plugin list. In DSH 0.4, seeing **Disable** means the plugin is already enabled. In the earlier layout, check that the switch is on.

<picture><source media="(max-width: 600px)" srcset="assets/first-enabled-en-small.png">![dsh-backstitch v0.1.6 is active. Its button reads Disable.](assets/first-enabled-en.png)</picture>

**Help is ready.** Paperclip mode is a separate switch for automatic reviews. Leave it off for your first exercise.

[Illustrated installation](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md#install) · [Windows offline kit](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.6/dsh-backstitch-0.1.6-Windows.zip) · [macOS package](https://github.com/ye-zi-ming/dsh-backstitch/releases/download/v0.1.6/dsh-backstitch-0.1.6.tgz) · [DSH Web and upgrades](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md#other-install)

<a name="help"></a>

## First exercise · Get the right dates in a table

Practice one small change. **Give an ambiguous column a precise name.** Everything you need is below. The screenshots use fictional data and highlight the controls in blue. AI reviews may use credits. Answers and scores vary by model.

### 1　Copy this into a new chat

You're ordering mugs for an event. You care about when the mugs ship. Start a **New session** in DSH, paste the request and send it.

```text
Make a table with the shop,
unit price and date.
Fern sells mugs at $18 each.
Quoted March 2, ships March 7.
Sail sells mugs at $16 each.
Quoted March 3,
no shipping date given.
```

### 2　Click Help under the finished reply

Move your pointer below the answer. Look for the **two sparkles** next to the copy and feedback buttons. In narrow windows only the icon appears. You can also do this on an older reply.

<picture><source media="(max-width: 600px)" srcset="assets/first-help-en-small.png">![The table uses March 2 and March 3. The blue outline highlights Help just below the answer.](assets/first-help-en.png)</picture>

In this example, March 2 and March 3 are the **quote dates**. If your model already showed the ship dates correctly, [skip to the check](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/README.en.md#check). If it asks which date to use, tell it “Ship date. Write ‘To confirm’ when it's missing.”

### 3　Read the feedback and choose a follow-up

Look at **How AI may read this** and **AI rewrite**. Two details matter here. Name the date you want and explain how to handle a missing value.

<picture><source media="(max-width: 600px)" srcset="assets/first-review-en-small.png">![The review explains the ambiguity. Copy and send posts the suggested correction immediately.](assets/first-review-en.png)</picture>

- Want to change the wording? Click **Copy**, paste it into the chat, edit it and send it yourself.
- Happy with the suggestion? **Copy and send** posts it to the current chat **immediately**. No second click is needed.
- Just looking? Click **Close**. Your review is saved. You can leave **Save as memory** and **Create skill** alone.

If the suggestion doesn’t fit and you haven’t sent a correction yet, send this in the same chat.

```text
Change “Date” to “Ship date”.
Use only the details
I gave you.
Write “To confirm” if the
ship date is missing.
Never substitute
the quote date.
```

<a name="check"></a>

### 4　Check two cells

| Shop | Unit price | Ship date |
| --- | --- | --- |
| Fern | $18 | **March 7** |
| Sail | $16 | **To confirm** |

Did Fern keep its actual ship date? Did Sail's missing date stay unknown? If so, you're done. Next time, start with “Show shop, unit price and ship date. Write ‘To confirm’ for missing dates.”

> **Try it elsewhere.** Ask for “amount paid” on an expense report or “meeting start time” on a calendar. Then tell AI what to do if that detail is missing.

<a name="mode"></a>

## Before you send · Write a book club reminder

**Turn on Paperclip mode when you want feedback as you work.** It reviews new messages automatically and can use model credits. For occasional reviews you can keep using **Help**.

### 1　Click the model name at the bottom right of the message box

Turn on **Paperclip mode**. You'll see your own model name where the screenshot says “Demo model”. **Timely alerts**, **Show scores in chat** and **Prompt enhancement** start on. Close the settings panel to return to the chat.

<div align="center">

![Click the model name, then switch on Paperclip mode.](assets/first-mode-en.png)

</div>

### 2　Type a draft and pause before sending

```text
Write a book club reminder.
Saturday at 3 pm,
second floor of the library.
Bring a book.
```

Click **Enhance**, the wand next to the model name. Save the send arrow for later.

<picture><source media="(max-width: 600px)" srcset="assets/first-composer-en-small.png">![The wand beside the model selector opens Enhance. Narrow layouts show only the icon.](assets/first-composer-en.png)</picture>

### 3　Review the original score and choose Replace draft

The time and place are clear. What's missing is **who will read it and where**. A message for a group chat sounds different from a notice on the library wall.

<div align="center">

![Check the score for your own wording, edit the preview, then choose Keep original or Replace draft.](assets/first-enhance-en.png)

</div>

**Replace draft only changes the text in the message box.** Check that the time, location and reminder to bring a book are still there. Then click Send. Prefer your wording? Choose **Keep original**.

### 4　Find Original draft under the reply

<picture><source media="(max-width: 600px)" srcset="assets/first-score-en-small.png">![The Original draft score appears under the book club message. Click it to open the evidence.](assets/first-score-en.png)</picture>

Click the score to see the reasons. **84.5** here is the score for your original wording. A preview alone adds nothing to the chart. Send the latest suggestion unchanged as the next message in the same chat to reuse that review and save a model call. If you edit it, Paperclip reviews the text you actually send.

<a name="growth"></a>

## How can I tell if I'm improving?

1. Open **Plugins → dsh-backstitch**. Under **Components**, click **dsh-backstitch** again, then **Learning progress**. You can also open **Settings → dsh-backstitch**. [See the buttons](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md#growth)
2. Select **Week**, switch **Score** from “Total” to **Wording** and keep the same review model when comparing scores.
3. In **Score details**, pick a review and click **Open original chat**. Find one word you could have made more specific and practice that change next time.

![A 12-week trend for Wording with 48 fictional reviews.](assets/progress-en.png)

One point is normal when you're starting out. This example uses 48 simulated reviews. If a score dips, look for an example like “Date”. To see whether the change helped, compare **how often you got it right on the first try** and **how often you had to fix it yourself**. [Compare approaches](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md#compare)

<a name="features"></a>
<a name="coach"></a>
<a name="notes"></a>
<a name="compare"></a>
<a name="history"></a>

## What else can I do?

| Situation | Try this |
| --- | --- |
| AI is preparing the sample I asked for. Should I interrupt? | [Decide when to wait and when to stop](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md#timing) |
| The same mistake keeps coming back | [Try another way to check the result](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md#coach) |
| A particular instruction worked well | [Reuse it, save a preference or create a skill](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md#notes) |
| I want to see whether I do less rework | [Review 30-day totals, changes and approvals](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md#history) |
| I want a different model for reviews | [Choose a model and check costs and privacy](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md#data) |

<a name="data"></a>

## If you get stuck

- **Can't find Help?** Wait for a complete answer and hover below it. Check the plugin is enabled. After updating, quit DSH completely and reopen it.
- **Can't find Enhance?** Turn on **Paperclip mode** and **Prompt enhancement**. Type a plain-text request. Look for the wand in a narrow window.
- **No score?** “Scoring…” means the review is still running. Greetings or insufficient evidence can leave a turn unscored. If it times out or the response was cut short, **Help** can retry using model credits.
- **Want to stop automatic reviews?** Click the model name and switch off **Paperclip mode**. Switching off **Show scores in chat** only hides the inline scores.

**Privacy and cost**　New reviews send relevant conversation text to the selected model. Enhance sends only the draft text. Cloud providers may charge for these requests. Use the fictional examples for practice and leave out passwords and private client data. [What gets sent](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md#data)

---

[Download v0.1.6](https://github.com/ye-zi-ming/dsh-backstitch/releases/tag/v0.1.6) · [Full guide](https://github.com/ye-zi-ming/dsh-backstitch/blob/main/GUIDE.en.md) · [DSH marketplace](https://awesome-dsh-plugin.com/p/ye-zi-ming/dsh-backstitch/) · [Report a problem](https://github.com/ye-zi-ming/dsh-backstitch/issues)

© 2026 [Zi-Ming Ye](https://github.com/ye-zi-ming) · [Proprietary license](LICENSE). Personal use, internal deployment and paid client work are permitted. External distribution, resale and product integration are prohibited.
