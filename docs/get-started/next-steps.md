---
description: "What to do once your agent is connected: the starter prompts the dashboard offers, what happens while your Hive is indexed, what each prompt shows you, and where to go next."
---

# Now what? Next steps after you connect

After you set up a [Hive](../concepts/glossary.md#hive), or the first time an agent connects to it, the dashboard offers three starter prompts on that Hive's page. Each prompt is written for the kind of data in the Hive, a repository or documents, and names your own [Index](../concepts/glossary.md#index). Each one shows something NeoHive does that your agent can't do on its own.

The prompts are optional, and you can try them in any order. The dashboard marks each prompt done after your agent has used NeoHive to answer it, so there is nothing to tick by hand.

## While your Hive is indexed

Your agent answers each prompt from your own files, so the prompts wait until NeoHive has indexed them. A short document is ready in seconds, but a long PDF or a large repository can take several minutes. In the meantime, the Hive page shows the progress of each Index. When every Index is ready, the prompts open by themselves, even if you left the Hive page while you waited.

You don't have to wait for indexing to finish. **Take the tour while you wait** walks you through the dashboard and then returns you to the Hive page. The prompts open there after indexing is done. **Show the prompts now** opens them straight away, but your agent's answers might miss files that NeoHive has not indexed yet.

If NeoHive can't index some of the files, the prompts still open and name what your agent can't search. If NeoHive can't index anything in the Hive, the Hive page says what went wrong and links to the Index where you can fix it. For example, you can upload a new copy of a damaged file there. After NeoHive indexes the new copy, the dashboard takes you back to the Hive page and opens the prompts. For more information about each error and how to fix it, see [Common errors](../troubleshooting/common-errors.md#uploads) and [Repository sync issues](../troubleshooting/sync.md).

## The starter prompts

The prompts for a Hive with only documents ask the same three things about its documents. The following table shows the prompts for a Hive with a repository, where `my-repo` is the name of your repository's Index:

| Prompt | What you paste | What it shows you |
| --- | --- | --- |
| **Ask** | `Explain how my-repo is structured and what each main folder does.` | Your agent answers from your indexed code, with real file paths. You don't paste any files into the chat. |
| **Discover** | `Find 2 things worth fixing in my-repo from what its search returns. Say which file each one is in, and save each one as a note.` | Your agent reviews your code and saves each finding as a [Memory](../concepts/glossary.md#memory) in the Hive. The findings stay after the chat ends. |
| **New chat** | `What weaknesses were found in my-repo, and which should I fix first?` | A fresh chat already knows what was found. The Memories belong to the Hive, so a teammate's agent finds them too. |

{% hint style="info" %}
The dashboard marks a prompt done only after you copy it with its copy button and your agent then uses NeoHive to answer it. Work done before copying a prompt never counts. A prompt that stays unmarked after your agent answers usually means the agent answered without NeoHive. The following prompt, sent before the starter prompt, makes the agent check NeoHive first:

```text
Check NeoHive before answering.
```
{% endhint %}

## Hide the prompts or show them again

After you close the pop-up, the prompts stay on the Hive page in a card titled **Getting started checklist**. The dashboard's home screen shows the same card until every prompt is done. The card opens the prompts again when you click it. Its close button (×) hides the card on both screens for everyone who uses the same NeoHive.

**Show again**, under **Tutorials** on the **General** tab of **Settings**, brings back a Hive's starter prompts, hidden or not, with none marked done. When you have more than one Hive, a list next to **Show again** chooses the Hive. The card comes only with a Hive's first run, so **Show again** is the way back to the prompts after you close them.

## After the starter prompts

The starter prompts show NeoHive working on one Index. The following pages take each idea further:

* **More context means better answers.** Every repository, document, and piece of team knowledge you add gives your agent more to answer from. For more information, see [What to add, and where](../context/what-to-add.md).
* **A correction lasts.** A correction you give once becomes a Memory, and the next session uses it. For more information, see [Teach your agent as you work](../results/teach.md).
* **The Hive answers questions.** A question such as "what did we decide about retries?" gets its answer from the Hive. For more information, see [Ask for context directly](../results/ask-directly.md).
* **The whole team shares one Hive.** Every agent connected to the same Hive gets the same Memories. For more information, see [Team workflows](../results/team-workflows.md).
