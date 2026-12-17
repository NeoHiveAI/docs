---
description: "What to do once your agent is connected: the dashboard's getting started checklist, what happens while your Hive is indexed, what each step shows you, and where to go next."
---

# Now what? Next steps after you connect

Your agent is connected, so what changes? When you finish setting up a [Hive](../concepts/glossary.md#hive), or the first time an agent connects to it, the dashboard opens a getting started checklist on that Hive's page. It has three prompts to paste into your agent. Each one shows something NeoHive does that your agent can't do on its own.

The checklist is optional. You can do the steps in any order, or skip them. Each step ticks itself after your agent has done it, so there is nothing to tick by hand.

## While your Hive is indexed

The prompts answer from your own files, so the checklist waits until NeoHive has indexed them. A short document is ready in seconds, and the checklist opens almost at once. A long PDF or a large repository can take several minutes.

In the meantime, the Hive page opens a pop-up named after your Hive, such as **Getting my-hive ready**. The pop-up shows the progress of each [Index](../concepts/glossary.md#index). After you close it, a banner with the same name stays on the Hive page. Once your agent connects, the dashboard's home screen shows the banner too. To see the pop-up again, click **Open** on the banner.

The progress line changes as NeoHive works through your files. The following table shows what each line means:

| Progress line | What NeoHive is doing |
| --- | --- |
| `Waiting to start` | Your files are queued, and NeoHive has not started on them yet. |
| `2 of 5 files done` | NeoHive is reading your files. For uploads, the line also names the file NeoHive is on. |
| `Making it searchable` | For a repository, NeoHive has read the files and is preparing them for search. |
| `1 of 2 Indexes ready` | The Hive has several Indexes, and the banner counts how many are done. |
| `Ready` | NeoHive has indexed every file. |

When every Index is ready, the checklist opens on the Hive page by itself. If you left the page or reloaded it, the checklist opens when you come back.

You can also use the pop-up's buttons while you wait. To learn your way around the dashboard, click **Take the tour while you wait**. The checklist doesn't open on top of the tour. If your Hive is ready when the tour ends, the checklist opens on the Hive page. To see the prompts before indexing finishes, click **Show the prompts now**. The checklist then warns that your agent's answers might miss files that are not ready yet.

### If an upload can't be indexed

Sometimes NeoHive can't read an uploaded file, for example because the file is damaged or protected with a password. If your other files were indexed, the checklist still opens. A note names the file that your agent's answers leave out. To remove that file, go to the **Uploads** tab of its Index.

If none of your uploads could be indexed, the banner says that your Hive could not be indexed. The checklist doesn't open by itself. To see the reason and fix the problem, do the following:

1. On the banner, click **Open**.
2. Click **Open the Index to fix it**. The Index opens on its **Uploads** tab.
3. Upload a new copy of the file, or a different file.

When the new file is indexed, the dashboard takes you back to your Hive and opens the checklist. A note in the checklist says `Your new upload worked.`

If you delete the file and upload nothing, the banner says **my-hive has no files yet**. To add a file, do the following:

1. On the banner, click **Open**.
2. Click **Open the Index to add a file**.

### If a repository can't be synced

A repository's first sync can fail too, for example when NeoHive can't log in to the repository. If nothing else in your Hive was indexed, the banner says that your Hive could not be indexed. The pop-up shows the error when NeoHive has one. To see the failed sync, do the following:

1. On the banner, click **Open**.
2. Click **Open the Index to fix it**. The Index opens on its **Sync history** tab.

For more information about each sync error and how to fix it, see [Repository sync issues](../troubleshooting/sync.md).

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

After you close the pop-up, the checklist stays on the Hive page as a card, and the dashboard's home screen shows the same card until every step is done. While your Hive is still being indexed, the card shows its progress instead, and you can't hide it. To open the list again, click the card. To hide it, click the close button (×) on the card. Hiding it hides the card for everyone who uses this NeoHive, on both screens.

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
