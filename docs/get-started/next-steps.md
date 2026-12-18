---
description: "What to do once your agent is connected: the dashboard's getting started checklist, what happens while your Hive is indexed, what each step shows you, and where to go next."
---

# Now what? Next steps after you connect

When you finish setting up a [Hive](../concepts/glossary.md#hive), or the first time an agent connects to it, the dashboard opens a getting started checklist on that Hive's page. The checklist has three prompts for your agent, and each one shows something NeoHive does that your agent can't do on its own.

The checklist is optional. You can do the steps in any order, or skip them. Each step ticks itself after your agent has done it, so there is nothing to tick by hand.

## While your Hive is indexed

Your agent answers each prompt from your own files, so the checklist waits until NeoHive has indexed them. A short document is ready in seconds, but a long PDF or a large repository can take several minutes. In the meantime, the Hive page shows the progress of each [Index](../concepts/glossary.md#index). When every Index is ready, the checklist opens by itself, even if you left the Hive page while you waited.

You don't have to wait for indexing to finish. **Take the tour while you wait** walks you through the dashboard and then returns you to the Hive page. The checklist opens there after indexing is done. **Show the prompts now** opens the checklist straight away, but your agent's answers might miss files that NeoHive has not indexed yet.

If NeoHive can't index some of the files, the checklist still opens and names what your agent can't search. If NeoHive can't index anything in the Hive, the Hive page says what went wrong and links to the Index where you can fix it. For example, you can upload a new copy of a damaged file there. After NeoHive indexes the new copy, the dashboard takes you back to the Hive page and opens the checklist. For more information about each error and how to fix it, see [Common errors](../troubleshooting/common-errors.md#uploads) and [Repository sync issues](../troubleshooting/sync.md).

## The three steps

Each prompt names your own data, such as the name of your repository's Index, and has its own copy button. A Hive with only documents gets the same three steps, written about its documents. The following table shows the prompts for a Hive with a repository:

| Step | What you paste | What it shows you |
| --- | --- | --- |
| **Ask** | `Explain how my-repo is structured and what each main folder does.` | Your agent answers from your indexed code, with real file paths. You don't paste any files into the chat. |
| **Discover** | `Find 2 things worth fixing in my-repo from what its search returns. Say which file each one is in, and save each one as a note.` | Your agent reviews your code and saves each finding as a [Memory](../concepts/glossary.md#memory) in the Hive. The findings stay after the chat ends. |
| **New chat** | `What weaknesses were found in my-repo, and which should I fix first?` | A fresh chat already knows what was found. The Memories belong to the Hive, so a teammate's agent finds them too. |

{% hint style="info" %}
A step ticks only after you copy its prompt with the copy button and your agent then uses NeoHive to do it. Work done before copying a prompt never ticks a step. A step that stays unticked after your agent answers usually means the agent answered without NeoHive. The following prompt, sent before the step's prompt, makes the agent check NeoHive first:

```text
Check NeoHive before answering.
```
{% endhint %}

## Hide the checklist or start it again

After you close the pop-up, the checklist stays on the Hive page as a card. The dashboard's home screen shows the same card until every step is done. The card opens the list again when you click it. Its close button (×) hides the card on both screens for everyone who uses the same NeoHive.

**Show again**, under **Tutorials** on the **General** tab of **Settings**, starts a Hive's checklist over, hidden or not. The Hive page opens with the checklist, and every step is unticked again. When you have more than one Hive, a list next to **Show again** chooses the Hive. The cards come only with a Hive's first run, so they don't come back, and **Show again** is the way back to a closed checklist.

## After the checklist

The checklist shows NeoHive working on one Index. The following pages take each idea further:

* **More context means better answers.** Every repository, document, and piece of team knowledge you add gives your agent more to answer from. For more information, see [What to add, and where](../context/what-to-add.md).
* **A correction lasts.** A correction you give once becomes a Memory, and the next session uses it. For more information, see [Teach your agent as you work](../results/teach.md).
* **The Hive answers questions.** A question such as "what did we decide about retries?" gets its answer from the Hive. For more information, see [Ask for context directly](../results/ask-directly.md).
* **The whole team shares one Hive.** Every agent connected to the same Hive gets the same Memories. For more information, see [Team workflows](../results/team-workflows.md).
