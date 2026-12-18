---
description: "A map of the NeoHive dashboard: its main screens, how you move between them, and what each one shows."
---

# Dashboard tour

The dashboard is where you manage your [Hives](../concepts/glossary.md#hive) and [Indexes](../concepts/glossary.md#index), and it opens in your browser. Use it to create a Hive, connect a repository, or see what your agents stored and searched. By default, the dashboard runs at `http://localhost:3577`. If you installed NeoHive with a different `NEOHIVE_PORT`, or on another machine, use that port or address instead.

A Hive is the workspace your agent connects to, and an Index is one store of searchable context inside a Hive. For more terms, see the [NeoHive glossary](../concepts/glossary.md).

<figure><img src="../.gitbook/assets/admin-dashboard.svg" alt="The diagram maps the dashboard. The main path runs from the Hives home screen at /, to a Hive page at /hives/hive-id when you click a Hive, and to an Index page when you click an Index row. Three more screens open from the sidebar on any screen: Create Hive at /hives/new, Data Sources at /sources, and Settings at /settings."><figcaption></figcaption></figure>

## Before your first Hive

The first time you open the dashboard, it asks you to accept the **NeoHive Design Partner Licence** agreement. For more information about the agreement, see [Accept the license agreement](licensing.md#accept-the-license-agreement).

While NeoHive has no Hives, the dashboard opens the **Welcome** screen instead of the home screen. **Welcome** explains Hives and Indexes, and then **Start setup** opens the setup wizard. The wizard creates your first Hive in three steps: **Name Hive**, **Configure first Index**, and **Install for your AI tools**. For the full steps, see [Install NeoHive](../get-started/install.md).

To go through the wizard again later, open **Settings** and click **Run setup wizard**. The wizard does not reset or delete anything.

## The home screen and sidebar

The home screen gives you an overview of all your Hives, with one card for each Hive. A card shows the Hive's number of Indexes and [Memories](../concepts/glossary.md#memory), and when it last synced. To open a Hive, click its card.

The sidebar lists the same Hives under **Hives**, so you can switch Hives from any screen. **New Hive**, **Data Sources**, and **Settings** are also in the sidebar.

Three totals across all of your Hives sit at the top of the home screen:

| Total | What it counts |
|---|---|
| **Total Memories** | Every Memory in every Hive, including indexed code and files |
| **Added via MCP** | Memories that your agents stored through [MCP](../concepts/glossary.md#mcp), for example with `memory_store` |
| **Queries (30d)** | Searches that agents and the dashboard ran in the last 30 days |

To show a 30-day trend line under each total, turn on **Trends**.

### The Hive menu

To see a Hive's actions, click the three-dot icon (⋮) on its card. In the sidebar, the same menu opens from the three-dot icon (⋯) that appears when you point at a Hive.

| Menu option | What it does |
|---|---|
| **Edit** | Changes the Hive's name and icon |
| **Pin** or **Unpin** | Keeps up to two Hives in a **Pinned** row at the top of the home screen. Only the card menu has this option |
| **Connect a client** | Opens the Hive's **Connections** tab with the install steps showing, where you pick your own agent |
| **Archive** | Moves the Hive to **Archived**, where you can restore it for 30 days. See [Manage Hives and Indexes](manage.md) |
| **Delete** | Deletes the Hive and everything in it. See [Manage Hives and Indexes](manage.md) |

## The Hive page

A Hive page shows how to connect agents to one Hive, the Indexes it searches, and what your agents did in it. It has three tabs: **Overview**, **Connections**, and **Activity**.

### Install Instructions

On the **Connections** tab, **Install Instructions** gives ready-made commands or steps that connect Claude Code, Claude Desktop, ChatGPT, Codex, or Cursor to the Hive. After an agent connects, the section collapses. To see the commands again, click **Reinstall**. For the full steps, see [Connect your agent](../get-started/connect/README.md).

### Indexes

On the **Overview** tab, **Indexes** lists every Index in the Hive, including any [Shared Index](../concepts/glossary.md#shared-index) from another Hive, which has a **Shared** badge. From the list, you can do the following:

- To open an Index, click its row.
- To add an Index, click **+** next to **Indexes**.
- To see an Index's actions, point at its row and click the three-dot icon (⋮). For what each action does, see [Manage Hives and Indexes](manage.md).

While a repository sync is running or waiting, the **Sync Queue** panel lists it above the tabs, whichever tab you are on.

### The stat cards

A row of stat cards sits above the tabs, so it shows whichever tab you are on:

| Card | What it shows |
|---|---|
| **Memories** | Every Memory in the Hive |
| **Saved by agents** | Memories your agents wrote themselves in the last 7 days |
| **Recalls** | Searches against the Hive in the last 7 days |
| **Last activity** | The most recent search, saved Memory, or sync |

### Activity

The **Activity** tab shows what your agents did in the Hive:

| Part | What it shows |
|---|---|
| **Learnings**, **Queries**, **Sync runs** | Memories your agents saved, searches they ran, and repository syncs with the number of files changed |
| **Tool usage** | Requests from each kind of agent, such as Claude Code or Cursor |

### Messages on the Hive page

The Hive page can show the following messages:

| Message | When it appears |
|---|---|
| A sync error, such as `A git command failed`, with `The <name> Index stopped syncing.` | An Index's last sync failed. To open the Index, click **Resolve on** followed by the Index name. For each error and its fix, see [Repository sync issues](../troubleshooting/sync.md) |
| `This Hive has no Indexes yet` | The Hive has only its [Knowledge Index](../concepts/glossary.md#knowledge-index). To add one, click **Add an Index** |
| `Selected models exceed your VRAM budget` | The Hive's Indexes use embedding models that do not fit in GPU memory together. Searches still work but run one Index at a time. See [Embedding models](embedding-models.md) |
| `A synced branch is no longer on the remote` | Someone renamed or deleted the branch an Index syncs. Open the Index and select another branch. See [Repository sync issues](../troubleshooting/sync.md) |
| `Failed to start Hive` | The Hive did not start within 30 seconds of opening it. Click **Retry**. If it fails again, check `docker logs neohive` for the cause |

## The Index page

An Index page shows one Index: its size, its last sync, and its settings. The stats at the top show the Index's **Memories** and the **Files** that have Memories in the Index. The stats also show the **Last sync** and the disk space the Index uses (**On disk**). On a [Code](../concepts/glossary.md#code-index) or [Documentation Index](../concepts/glossary.md#documentation-index), **Trigger sync** at the top of the page starts a sync right away.

The page has the following tabs:

| Tab | Shown for | What's there |
|---|---|---|
| **Showcase** | Every Index | The files or Memories that agents retrieve most often |
| **Files** | [Files Indexes](../concepts/glossary.md#files-index) | Uploaded files and a drop zone for more. See [Add documents and PDFs](../context/documents.md) |
| **Sync Settings** | Code and Documentation Indexes | **Sync history**, the connection, branch, **Sync interval**, file filters, and **Pause syncing**. See [Keep it up to date](../context/repositories/sync.md) |
| **Index Info** | Every Index | Name, description, [embedding model](../concepts/glossary.md#embedding-model), **Embedding history**, **Share Index**, **Move Index**, and **Danger zone**. See [Embedding models](embedding-models.md) and [Manage Hives and Indexes](manage.md) |

When a sync fails, a message box at the top of the page names the error. For each error and its fix, see [Repository sync issues](../troubleshooting/sync.md). When you change the embedding model, a message box shows the progress as NeoHive embeds the Index's Memories again. For more information about changing the model, see [Embedding models](embedding-models.md).

## The Data Sources screen

**Data Sources**, in the sidebar, lists the connections that NeoHive uses to sync your Indexes, such as a GitHub or GitLab token. Services you have connected appear under **Connected**. **Available** lists every service, including the ones you have connected. From **Available**, you can add another connection to a service, such as a second GitHub token. To add, check, or replace a connection, see [Data sources and credentials](data-sources.md).

## The Settings screen

The Settings screen has the following cards:

| Card | What you do there |
|---|---|
| **Default Index Type** | Select **Knowledge Base** or **Code Repository** as the default for new Indexes. You can still choose a different type for each Index |
| **Server Status** | See whether your browser can reach NeoHive. To check again, click **Retry** |
| **Setup Wizard** | **Run setup wizard** takes you through setup again. The wizard does not reset or delete anything |
| **Licence Key** | **Manage licence** opens your license status. For more information, see [Licensing](licensing.md) |
| **Design Partner Licence Agreement** | **View licence** shows the agreement you accepted on first run |
| **Anonymous Telemetry** | Turn off sharing of anonymized performance data. NeoHive never sends your prompts, code, or Memories |
| **Tutorials** | **Show again** starts a Hive's getting started checklist over. For more information, see [Now what? Next steps after you connect](../get-started/next-steps.md#hide-the-checklist-or-start-it-again) |

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `Cmd+K` or `Ctrl+K`, or `/` | Search palette: jump to a Hive, a connection, **Data Sources**, or **Settings** |
| `G` then `D` | Home screen |
| `G` then `S` | **Settings** |
| `Cmd+B` or `Ctrl+B` | Show or hide the sidebar |
| `?` | All shortcuts |
