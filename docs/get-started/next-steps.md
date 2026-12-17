---
description: "What to do once your agent is connected: the dashboard's getting started checklist, what happens while your Hive is indexed, what each step shows you, and where to go next."
---

# Now what? Next steps after you connect

Your agent is connected, so what changes? When you finish setting up a [Hive](../concepts/glossary.md#hive), or the first time an agent connects to it, the dashboard opens a getting started checklist on that Hive's page. It has three prompts to paste into your agent. Each one shows something NeoHive does that your agent can't do on its own.

The checklist is optional. You can do the steps in any order, or skip them. Each step ticks itself after your agent has done it, so there is nothing to tick by hand.

## While your Hive is indexed

The prompts answer from your own files, so the checklist waits until NeoHive has indexed them. A short document is ready in seconds, but a long PDF or a large repository can take several minutes. In the meantime, the Hive page shows the progress of each [Index](../concepts/glossary.md#index). When every Index is ready, the checklist opens by itself, even if you left the Hive page while you waited.

You don't have to wait for it. To learn your way around the dashboard first, click **Take the tour while you wait**. When the tour ends, you return to the Hive page, and the checklist opens once indexing is done. To try the prompts early, click **Show the prompts now**. Your agent's answers might then miss files that NeoHive has not indexed yet.

If only some files could not be indexed, the checklist still opens and names what your agent can't search. If nothing in the Hive could be indexed, the Hive page says what went wrong. It also links to the Index where you can fix it. For example, you can upload a new copy of a damaged file. When the new copy is indexed, the dashboard takes you back to the Hive page and opens the checklist. For more information about each error and how to fix it, see [Common errors](../troubleshooting/common-errors.md#uploads) and [Repository sync issues](../troubleshooting/sync.md).

## The three steps

Each prompt names your own data, such as the name of your repository's Index. To copy a prompt, click the copy button next to it, and then paste it into your agent. The following table shows the prompts for a Hive with a repository. A Hive with only documents gets the same three steps, written about your documents instead:

| Step | What you paste | What it shows you |
| --- | --- | --- |
| **Ask** | `Explain how my-repo is structured and what each main folder does.` | Your agent answers from your indexed code, with real file paths. You don't paste any files into the chat. |
| **Discover** | `Find 2 things worth fixing in my-repo from what its search returns. Say which file each one is in, and save each one as a note.` | Your agent reviews your code and saves each finding as a [Memory](../concepts/glossary.md#memory) in the Hive. The findings stay after the chat ends. |
| **New chat** | `What weaknesses were found in my-repo, and which should I fix first?` | A fresh chat already knows what was found. The Memories belong to the Hive, so a teammate's agent finds them too. |

Paste the **New chat** prompt into a new chat, not the one you used for **Discover**. In the same chat, the agent can answer from what it already said, and you don't see the Memories come back. **New chat** ticks when your agent finds any Memory saved earlier, so it works before **Discover** too if the Hive already has Memories. On a Hive with none, do **Discover** first, so there is something to find.

{% hint style="info" %}
A step ticks only after you copy its prompt with the copy button, and only when your agent then uses NeoHive to do it. So work you do before copying a prompt never ticks a step. If a step stays unticked after your agent answers, send your agent the following prompt, and then paste the step's prompt again:

```text
Check NeoHive before answering.
```
{% endhint %}

## Hide the checklist or start it again

After you close the pop-up, the checklist stays on the Hive page as a card, and the dashboard's home screen shows the same card until every step is done. To open the list again, click the card. To hide it, click the close button (×) on the card. Hiding it hides the card for everyone who uses this NeoHive, on both screens.

To start the checklist again, hidden or not, follow these steps:

1. In the dashboard, click **Settings**.
2. On the **General** tab, go to **Tutorials**.
3. Next to **Getting started checklist**, select the Hive. The list shows only when you have more than one Hive.
4. Click **Show again**.

The Hive page opens with the checklist, and every step starts unticked, so you copy each prompt and run it again. The cards on the Hive page and the home screen are only for a Hive's first run, so they don't come back. To open the checklist again after you close it, click **Show again** in Settings.

## After the checklist

The checklist shows NeoHive working on one Index. The pages that follow take each idea further:

* **Add the rest of your context.** More repositories, documents, and team knowledge give your agent more to answer from. See [What to add, and where](../context/what-to-add.md).
* **Teach your agent as you work.** A correction you give once becomes a Memory the next session uses. See [Teach your agent as you work](../results/teach.md).
* **Ask for context directly.** Questions like "what did we decide about retries?" get answers from the Hive. See [Ask for context directly](../results/ask-directly.md).
* **Share the Hive with your team.** Every agent connected to the same Hive gets the same Memories. See [Team workflows](../results/team-workflows.md).
