---
description: "What to do once your agent is connected: the starter prompts to try, what happens while your Hive is indexed, what each prompt shows you, and where to go next."
---

# Now what? Next steps after you connect

When you set up a [Hive](../concepts/glossary.md#hive), or an agent first connects to it, there are three starter prompts to try with NeoHive. They're written for the data in your Hive, a repository or documents, and they name your own [Index](../concepts/glossary.md#index). Each one shows something NeoHive does that your agent can't do on its own.

The prompts are optional, and you can try them in any order. The dashboard marks each one done after your agent uses NeoHive to answer it.

## While your Hive is indexed

Your agent answers the prompts from your own files, so the prompts wait until NeoHive has indexed them. A short document is ready in seconds, but a large repository can take several minutes. When indexing finishes, the prompts open by themselves.

You don't have to wait. You can take the dashboard tour in the meantime, or open the prompts early. Early answers might miss files that NeoHive hasn't indexed yet.

If NeoHive can't index some files, the prompts still open and name what your agent can't search. If NeoHive can't index anything, the dashboard says what went wrong and where to fix it, and the prompts open after the fix is indexed. For more information about each error and how to fix it, see [Common errors](../troubleshooting/common-errors.md#uploads) and [Repository sync issues](../troubleshooting/sync.md).

## The starter prompts

A Hive with only documents gets the same three prompts, asked about its documents. The following table shows the prompts for a Hive with a repository, where `my-repo` is your repository's Index:

| Prompt | What you paste | What it shows you |
| --- | --- | --- |
| **Ask** | `Explain how my-repo is structured and what each main folder does.` | Your agent answers from your indexed code, with real file paths. You don't paste any files into the chat. |
| **Discover** | `Find 2 things worth fixing in my-repo from what its search returns. Say which file each one is in, and save each one as a note.` | Your agent reviews your code and saves each finding as a [Memory](../concepts/glossary.md#memory) in the Hive. The findings stay after the chat ends. |
| **New chat** | `What weaknesses were found in my-repo, and which should I fix first?` | A fresh chat already knows what was found. The Memories belong to the Hive, so a teammate's agent finds them too. |

{% hint style="info" %}
A prompt that your agent answers without NeoHive isn't marked done. The following prompt, sent first, makes your agent check NeoHive before it answers:

```text
Check NeoHive before answering.
```
{% endhint %}

## Hide the prompts or show them again

The prompts stay in a **Getting started checklist** card until every one is done. Hiding the card hides it for everyone who uses the same NeoHive. **Show again** in **Settings** brings a Hive's prompts back at any time, with none marked done.

## After the starter prompts

The starter prompts show NeoHive working on one Index. The following pages take each idea further:

* **More context means better answers.** Every repository, document, and piece of team knowledge you add gives your agent more to answer from. For more information, see [What to add, and where](../context/what-to-add.md).
* **A correction lasts.** A correction you give once becomes a Memory, and the next session uses it. For more information, see [Teach your agent as you work](../results/teach.md).
* **The Hive answers questions.** A question such as "what did we decide about retries?" gets its answer from the Hive. For more information, see [Ask for context directly](../results/ask-directly.md).
* **The whole team shares one Hive.** Every agent connected to the same Hive gets the same Memories. For more information, see [Team workflows](../results/team-workflows.md).
