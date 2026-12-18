# NeoHive docs style guide

This is the official style reference for the NeoHive documentation site. Follow it whenever you write or review a page in the docs.

**Scope:** the public NeoHive docs site, which is the GitBook site built from the `docs/` directory of the `NeoHiveAI/docs` repository. That covers page text, headings, tables, callouts, image alt text, and the `description:` frontmatter of every page. It does not cover text inside the NeoHive app (dashboard labels, tooltips, empty states, error messages, and the in-app guides in `frontend/src/lib/content/guides/`), release notes, code comments, or the internal docs in `internal/`.

**Provenance:** based on the Google developer documentation style guide (https://developers.google.com/style), checked against its highlights page on 2026-10-04 and again on 2026-10-29, its procedures page (https://developers.google.com/style/procedures), tables page (https://developers.google.com/style/tables), images page (https://developers.google.com/style/images), excessive claims page (https://developers.google.com/style/excessive-claims), accessibility page (https://developers.google.com/style/accessibility), and full word list (https://developers.google.com/style/word-list) on 2026-10-29, its abbreviations page (https://developers.google.com/style/abbreviations) on 2026-10-07, its cross-references page (https://developers.google.com/style/cross-references) on 2026-10-08, and its future-features page (https://developers.google.com/style/future) on 2026-10-09. Updated on 2026-11-02 with page types and the overview page style. Where this guide is stricter than Google's, the stricter rule wins. Plain English comes first, ahead of every other rule here.

## Plain English (Critical)

Every other rule in this guide serves this section. If a sentence follows every formatting rule but a new user cannot understand it on the first read, the sentence is wrong.

| Rule | Explanation |
| --- | --- |
| **Write complete sentences.** | Every sentence has a subject and a verb and makes sense on its own. Fragments like "Not supported." or "Saved to dashboard." leave the reader to guess what is not supported or what was saved, and a guess is often wrong. The one exception is the bold lead-in of a list item, described in [Lists with a bold lead-in](#lists-with-a-bold-lead-in), where the full sentences that follow carry the meaning. |
| **Keep sentences short: aim for 20 words or fewer.** | Put one idea in each sentence. A long sentence with several clauses makes the reader hold the start in mind while they parse the end, and readers working in a second language often lose track of the meaning. In a table, apply the limit to each cell. |
| **Use the simplest word that is accurate.** | Write "use" instead of "utilize", "start" instead of "initiate", "help" instead of "facilitate", and "about" instead of "approximately". Formal words slow the reader down and add nothing. |
| **Explain a technical term the first time you use it, or replace it.** | Say what the thing does in everyday words, for example "an embedding (a list of numbers that captures what a piece of text means)". An unexplained term blocks a new user, and they leave the page to look it up. |
| **Spell out an abbreviation the first time it appears on a page, unless most readers already know it.** | This follows Google's abbreviations rule. Write "Server-Sent Events (SSE)", then "SSE" afterwards. Readers who land on a page from search never saw the page where you defined it. If the first mention is in a heading, spell the abbreviation out in the paragraph after the heading. |
| **Do not spell out the abbreviations NeoHive readers already know.** | These are MCP, API, URL, CLI, HTTP, SSH, GPU, CPU, CI, VPN, and WSL. NeoHive readers are developers who run coding agents, so expanding these terms on every page adds noise. Keep spelling out PAT and OCR, because fewer readers know them. "Personal access token" is also the name GitHub and GitLab show on screen. Every abbreviation on this list has a glossary entry for readers who look it up. When you add an abbreviation to the list, add its glossary entry too. |
| **Do not explain common terms that readers already know.** | Write "On an Apple Silicon Mac, NeoHive uses the Mac's GPU", not "Apple Silicon, the chips in newer Macs, ...". NeoHive readers are developers who run coding agents, so a definition of a general term such as Apple Silicon, Docker, a container, a branch, or a token slows them down and reads as if the docs think they are beginners. Explain only NeoHive's own terms, such as Hive, Index, and Memory, and link them to the glossary instead of defining them in the sentence. Give a concrete fact the reader needs, such as which Macs count, when it decides what they do. |
| **Link the first mention of MCP on each page to the glossary.** | Write `[MCP](concepts/glossary.md#mcp)`. MCP is central to NeoHive and newer than the other known abbreviations, so some readers still need the definition. Do not link the other known abbreviations. Google treats a known term as needing no help, and links on everyday words such as URL make a page harder to read. |
| **Write coherent paragraphs.** | Open each paragraph with the sentence that states its point, and make each later sentence follow from the one before. A paragraph that jumps between ideas forces the reader to rebuild the logic you skipped. Link each sentence to the one before it: pick up the thing it ended on ("on that machine"), give a reason ("so you know the step worked"), or draw a contrast ("NeoHive checks one secret of its own"). Correct sentences in a row are still a list if no sentence leads into the next. For example, "NeoHive runs in a Docker container. You install NeoHive once. Installation takes three steps." reads as three facts. "NeoHive runs in a Docker container on a machine you control. You install NeoHive once on that machine" reads as one idea. A list of facts passes every other check in this guide, which is why reviewers miss it, so read the paragraph aloud and listen for the place where it stops connecting. |
| **Name the thing instead of writing "it" or "this".** | Write "The sync finishes in a few minutes", not "This finishes in a few minutes". A pronoun with an unclear target is the most common cause of misread instructions. |
| **Say exactly what happens.** | Write "NeoHive deletes the Index and you cannot recover it", not "The Index may be affected". Vague wording hides the one fact the reader needed. |

| Instead of this | Write this |
| --- | --- |
| In order to initiate the synchronization process, utilize the Trigger sync button. | To start a sync, click **Trigger sync**. |
| Not available for Knowledge Indexes. | You cannot share a Knowledge Index. |
| Should the connection fail, a retry will be attempted. | If the connection fails, NeoHive tries again. |
| It is recommended that you back up your data. | Back up your data first. |
| NeoHive runs in a Docker container. You manage Hives from a dashboard. (Two facts side by side, with no point that links them.) | You run NeoHive yourself, so your content stays on a machine you control. NeoHive runs in a Docker container, and the same container serves the dashboard where you manage your Hives. |

## Page types (Must Follow)

Every page has a type, and the type sets how dense the page is. Readers arrive at an overview page to decide where to go, so it is short and easy to scan. Readers arrive at a deeper page to understand something or get it done, so it explains as much as the topic needs.

| Page type | Pages | How the page reads |
| --- | --- | --- |
| **Overview** | Welcome (`README.md`), What is NeoHive, and a landing page that only leads into its child pages, such as Add a repository | Short sections with one idea each. Cards link to the next pages, and lists with a bold lead-in carry the problems and benefits. The tone follows the public website and leads with what the team gets. See [Overview pages](#overview-pages-must-follow). |
| **Getting started** | Quickstart, Install NeoHive, Connect your agent and its four agent pages, and Your first session | Numbered steps. After each step, show what the reader sees, such as the command's output, so they know the step worked. |
| **Concept** | Core Concepts, Dashboard tour, and the Security and privacy pages | Prose leads, supported by a diagram and a list or table where the facts need one. A concept page explains why as well as what, so it can be longer and more technical than an overview page. |
| **Guide** | The Get better results pages, and What to add, and where | Advice on how to work with NeoHive, built on examples: what to say, what you notice, what to do instead. Mix prose with example prompts, a lookup table, or a diagram, as the advice needs. |
| **Task** | The other Add your context pages, and the Administration pages except Dashboard tour | A short introduction, then numbered steps. Background goes before or after the steps, not inside them. |
| **Reference** | The Reference pages, including the Glossary | Tables for lookup, with an introduction of two or three sentences. |
| **Troubleshooting** | The Troubleshooting pages | Lead with what the reader sees, such as the exact error message, then give the cause and the fix. See [Documenting errors](#documenting-errors-must-follow). |

- **A page that fits two types follows the type of its main job.** For example, What the plugin does automatically is a guide with a reference table of hooks, and Licensing is a task page that also explains the license. Use the other type's format only for the section that needs it.
- **When you add a page, decide its type first.** If no row fits, add a row to this table in the same change.
- **Use the overview style on overview pages only.** Concept, task, reference, and troubleshooting pages carry detail the reader came for. Do not cut that detail, or turn its reasoning into bullets, to make a deeper page look like an overview page.
- **Lighter is not shorter in content.** An overview page says less because it links to the page that says more, not because it leaves facts out. Every claim on an overview page has a deeper page behind it.

## Page structure (Must Follow)

| Rule | Explanation |
| --- | --- |
| **Open every page with an introduction that answers three questions.** | What is this thing, in plain words? Why or when does the reader need it? What can they do with it here? Answer the third question in terms of the topic, not the page, as [Open on the topic, not on the page](#page-structure-must-follow) describes. A page that opens with a one-line summary assumes the reader already knows the topic, and a reader from search does not. On an overview page, a one-line tagline and one short paragraph answer all three. |
| **Keep each paragraph to one idea and about three to five sentences.** | Short paragraphs are easy to scan. A paragraph that covers two ideas becomes a slab of text, so split it. |
| **Vary how introductions are worded.** | Do not open every page with the same stock sentences, such as "You need this page when..." followed by "This page helps you...". A template repeated on every page reads as a form, and readers learn to skip it. Write each introduction for its own topic. |
| **Explain each topic in full on one page only. Elsewhere, summarize it and link to that page.** | Before you explain a topic, look it up in `internal/topic-owners.md` in the `NeoHiveAI/docs` repository, which names the page that owns each topic. When you add, move, rename, or delete a page, update that file in the same change. An out-of-date map lets the next writer explain a topic a second time. On other pages, give a one or two sentence summary, then link to the full page, for example "For more information, see [Hives, Indexes, and Memories](../concepts/hives-indexes-memories.md)." Two full explanations of one topic drift apart as each is edited, and the reader cannot tell which is right. If no page covers the topic and it needs more than a short summary, give it its own page. |
| **Do not set a word limit for a page. Limit its scope instead.** | Explain as much as the topic needs. Each page covers one task or one idea, so length stays reasonable. When a page grows long because it covers two topics, split it into two pages. Do not cut needed explanation to make a page shorter. |
| **Reference pages can have a shorter introduction.** | A reference page, such as a list of commands or settings, is for looking things up. Its introduction still says what the list covers and when the reader needs it, in two or three sentences. |
| **Keep the introduction to about two short paragraphs before the first diagram.** | Do not open straight into a diagram, and do not let the introduction run longer than the reader needs to know what the page is about. |
| **Open on the topic, not on the page.** | Do not write "This page lists...", "This page helps you...", or "The steps that follow name...". State the scope through the topic instead: write "Before a security review, check what each outbound connection sends and whether you can block it", not "This page lists each outbound connection, what it sends, and whether you can block it". The reader came for the topic, and a sentence about the page delays it on every page they open. This is a house rule. Google's Technical Writing One course suggests openings such as "This document describes...", but these docs follow the GitHub Docs pattern of opening on the subject, as in "Attach local images and videos to issues, pull requests, and comments without leaving the command line." |
| **Say each thing once on a page.** | When a sentence, a diagram, and a list all name the same stages, keep the diagram and the list and cut the sentence. Do not redefine a term the page already links to the glossary. |
| **Cut sentences that state the obvious.** | For example, "You create Hives in the dashboard" on a concepts page. A sentence the reader already knows slows them down on the way to the one they need. |
| **Leave out what the screen tells the reader when it matters.** | Before you keep a sentence about the dashboard, ask whether a reader who skipped it would get stuck or make a wrong choice. If not, cut it. That covers how the app keeps track for the reader (a step is marked done), how it fills in text for them (a prompt names your own Index), a fix for a hiccup the screen already explains (a prompt to send when a step stays unmarked), and where something sits (on the Hive page, on the General tab). Each one makes the page longer, turns it into a manual for the screen, and goes wrong at the next layout change. Keep what the reader needs before they open the screen: what they get, why it matters, and what to expect. |
| **Outside numbered steps, describe what the dashboard does instead of telling the reader where to click.** | Write "**Show the prompts now** opens the prompts early", not "To try the prompts early, click **Show the prompts now**". A sentence of instructions in a paragraph is a procedure with no numbers, so the reader loses their place, and the screen already labels the button. Use click-by-click instructions only in a numbered procedure, as [Procedures and instructions](#procedures-and-instructions-must-follow) describes. |

## Page layout (Must Follow)

A page mixes a few kinds of block, and each block earns its place. A page that is all bullets, all tables, or all callouts is hard to scan, and a page that forces in a block it does not need looks busy.

| Rule | Explanation |
| --- | --- |
| **Mix block types on a page, and use each only where it fits.** | Combine prose with a list, a table, a diagram, or tabs as the content needs. Do not add a block type to fill a quota. |
| **Use a table wherever it makes facts easier to scan, but do not stack lists and tables back to back.** | A table can go anywhere the content needs one, including inside a step of a numbered procedure. Facts that share the same fields are hard to scan in a sentence. Two lists or a list and a table back to back read like slides, so put a sentence between them that connects one to the next. |
| **Keep some plain sentences on every page.** | Lists and tables hold facts. Sentences carry the reasoning that connects them. |
| **Do not nest bullets, and avoid long runs of bullets.** | When several items share the same fields, such as a mistake, what you notice, and the fix, use a table instead. |
| **Use a table for lookups and real comparisons.** | Good uses are "what you notice and the fix" and "what you say and what it narrows to". A two-row table or a table of single facts is a list. |
| **Use tabs for content that differs by tool.** | For example, one tab each for Claude Code, Codex, and Cursor. Each reader opens their own tab instead of reading every tool's steps. |
| **Do not hide content the reader needs in a collapsible block.** | Readers skip a closed block, and browser search might not find text inside it. Keep `<details>` for optional detail. |
| **Use a numbered list, not numbered cards, for a short sequence.** | Cards suit links to other pages. Three big cards for three short points look heavy. |

## Overview pages (Must Follow)

These rules shape the Welcome page, What is NeoHive, and section landing pages. Deeper pages follow the rest of this guide, as [Page types](#page-types-must-follow) describes.

| Rule | Explanation |
| --- | --- |
| **Frame the problem the way the website does.** | Lead with the team problem: each developer teaches their own agent, and what one person teaches never reaches a teammate. Every agent starting from zero and context files that grow without limit come after it, as supporting points. Check the messaging on `neohive.ai` before you write an overview page, so the docs and the website tell the same story. |
| **Open with a tagline and one short paragraph.** | A bold one-line tagline can follow the H1, such as "**Coding agents that share what your whole team knows.**" Then one short paragraph starts from the team's situation, says what NeoHive is, and says what changes for the team, as the overview rule in [Voice and tone](#voice-and-tone-must-follow) describes. Use a tagline on overview pages only. |
| **Get the reader to the next step in the first screen.** | On the Welcome page, put a **Start here** set of cards right after the opening paragraph, with the Quickstart first. A new reader reaches the install without scrolling past explanation. |
| **Use cards for links to other pages, and only for links.** | Write cards as `<table data-view="cards">`, as on the Welcome page. Each card has an icon, a bold title that matches the target page's title or states what NeoHive does, one sentence on what the reader gets there, and a hidden content-ref to the page. Use six cards, as [Use six cards in a card table, or another multiple of six](#links-and-images-must-follow) explains. Content that is not a link goes in a list or a paragraph. |
| **Give the problem one short section.** | The Welcome page names the problem in a few bullets. The full explanation belongs on What is NeoHive, which owns the topic in `internal/topic-owners.md`. Do not explain it a third time on another page. |
| **Break up a paragraph that lists several facts.** | When a paragraph names four benefits in a row, write them as a list with a bold lead-in. Keep plain sentences for reasoning that links one point to the next. A list does not excuse disconnected sentences: introduce it with a complete sentence, make the sentences inside each item follow from each other, and start the paragraph after the list from what the list ended on. Where this rule and **Write coherent paragraphs** pull different ways, **Write coherent paragraphs** wins, because a list of facts with nothing linking them reads as generated text whether it sits in a paragraph or in bullets. |

### Lists with a bold lead-in

A list with a bold lead-in opens each item with a short bold phrase that states the point, followed by one or two full sentences that back it up. For example:

```markdown
* **Notes stick.** What your team teaches the agent, such as a convention or a bug fix, is stored as a Memory in your Hive.
* **Only what the task needs.** The agent gets back the matching parts, not a whole context file.
* **Your content stays with you.** NeoHive runs on a machine you control, and your content stays there.
```

- **Make the lead-in a claim the reader can scan.** Write "**Notes stick.**", not "**Memories.**". A reader who reads only the bold text still gets the point.
- **Use three to five items with the same shape.** Two items read better as a sentence, and more than five turn into a wall of bold text.
- **Keep the list one level deep, and end each lead-in with a period.**
- **Introduce the list with a complete sentence, as every list needs.** A heading alone does not count. Without the sentence, the list starts with no context and reads as a slide.
- **Make the sentences after each lead-in follow from each other.** **Write coherent paragraphs** applies inside each item. Two unrelated sentences after a bold phrase are the same list of facts this format is meant to break up.
- **Use this format on any page with parallel points, not only overview pages.** For example, the habits on Habits that compound use it as a numbered list. Do not use it for steps the reader follows in order.

## Voice and tone (Must Follow)

| Rule | Explanation |
| --- | --- |
| **Address the reader as "you".** | Write "You can share an Index with another Hive", not "Users can share an Index" or "We let you share an Index". Second person tells the reader the instruction is for them. |
| **Use active voice.** | Write "NeoHive saves your changes", not "Your changes are saved". Passive voice hides who does the action, so the reader cannot tell whether they need to do something. |
| **Use present tense.** | Write "The page shows your results", not "The page will show your results". The future tense makes a normal, immediate result sound delayed or uncertain. |
| **Be friendly and direct, not chatty.** | Contractions such as "don't" and "you're" are fine. Jokes, exclamation marks, and slang are not, because they do not translate and they become tiresome on repeat reads. |
| **On overview and concept pages, start from the reader's situation and bring NeoHive in as the answer.** | Describe what the reader runs into first, such as "A correction you make in your agent doesn't reach a teammate's agent", then why the usual workarounds fall short, such as a shared context file that grows with every note, then what NeoHive does about it. Lead with the team problem, as [Frame the problem the way the website does](#overview-pages-must-follow) describes. A page that names NeoHive in every sentence reads like a product sheet, and the reader has no reason yet to care what the product does. Task pages, such as install and connect pages, stay plain steps: a story in front of a procedure only delays the first step. This rule is about the product pitch, not about facts: a sentence that says how NeoHive runs, such as "NeoHive runs as a server" on the network page, is the premise the page rests on, so it stays first. |
| **Use concrete details from the reader's work, not categories.** | Write "the library you moved off last quarter", not "outdated dependencies". A detail the reader recognizes from their own week lands, and a category reads as filler they skim past. |
| **End a problem section with what the reader needs, in the problem's own words.** | Write "What your team needs is one persistent memory that every agent reads from and every teammate adds to. NeoHive is that memory." Do not close with a rhetorical question such as "So how do we fix this?". The next sentence or heading answers it at once, so the question only delays the answer, and "we" puts the writer in the reader's place. |
| **When readers arrive with a yes-or-no question, answer it first.** | On security and privacy pages, put the key fact, such as which outbound connections NeoHive makes, before the details that support it. A reader who has to get through three paragraphs to learn whether their data is safe assumes the answer is being hidden. |
| **When you reword a paragraph, keep every premise, topic sentence, and consequence.** | Before you finish, compare the old and new versions sentence by sentence, and check that each fact in the old version is still in the new one. Rewording for tone or rhythm tempts you to cut the plain sentences, but those often carry the point: "A Hive is shared" is the reason the "Built for teams" section exists, "NeoHive copies your repositories" tells a security reviewer the content is a copy, and "so automatic recall uses the Hive for this project" is why the `--scope project` flag matters. A rewrite that drops one reads better and says less, and no reviewer notices the missing fact. |
| **Vary sentence length, and do not repeat the same connector.** | Mix short sentences with longer ones, and avoid a run of "so" or "and" clauses, such as "A Hive is shared, so... so... so...". A repeated pattern reads as generated text, and the reader stops taking in each point. |
| **Do not call a task easy or simple.** | Avoid "simply", "just", "easy", and "obviously". A reader who is stuck now also feels slow, and the word adds no information. |
| **Do not write "please" in instructions.** | Write "Enter your token", not "Please enter your token". "Please" lengthens every step and makes a required action sound optional. |
| **Do not pre-announce features.** | Describe what NeoHive does today. A promise of a future feature goes stale, and readers plan around it. An on-screen label such as **Coming soon** can be quoted, because it describes what the reader sees. |
| **Write "might" or "can", not "may".** | "May" can mean permission or possibility, and the reader cannot tell which. Write "might" for something that might happen and "can" for something the reader is able to do, as [Common words to replace](#common-words-to-replace-quick-reference) lists. |
| **Match the tone to the page type.** | Overview pages can use the public website's tone, start from the team's problem, and then say what the team gets. Concept, task, reference, and troubleshooting pages stay plain and direct. See [Page types](#page-types-must-follow). |

## Writing for a global audience (Must Follow)

| Rule | Explanation |
| --- | --- |
| **Use standard American spelling and punctuation.** | Pick one variant and keep it, because mixed spelling ("color" and "colour") looks careless and confuses translation tools. Quoted on-screen labels are the exception: copy them exactly, even when the app spells them differently. |
| **Avoid idioms, metaphors, and cultural references.** | Write "start" instead of "kick off", and "check" instead of "sanity check". Idioms often make no sense when read literally or machine-translated. |
| **Avoid Latin abbreviations.** | Write "for example" instead of "e.g.", "that is" instead of "i.e.", and "and so on" instead of "etc.". Many readers do not know what these abbreviations mean, and screen readers pronounce them inconsistently. |
| **Write dates so they cannot be misread.** | Write "October 4, 2026" or "2026-10-04", never "04/10/2026". The numeric form means April in some countries and October in others. |
| **Use inclusive, neutral language.** | Write "allowlist" and "blocklist", "primary" and "replica", and "they" for a person whose gender you do not know. Exclusionary terms push readers away from the product. |

## NeoHive terms (Must Follow)

| Rule | Explanation |
| --- | --- |
| **Capitalize product objects: Hive, Index, Memory, Shared Index.** | Also capitalize the Index kinds: Code Index, Documentation Index, Files Index, and Knowledge Index. They are names of things in the app, and the capital letter tells the reader the word means the NeoHive object, not the everyday word "memory" or "index". |
| **Keep "index" lowercase when it is a verb or describes something.** | Write "NeoHive indexes your repository", "the indexed files", and "the `index` parameter". Write "the Index page" with a capital, because that page belongs to the Index object. Capitalizing the verb makes the reader look for an object that the sentence never names. |
| **Keep "memory" lowercase when it means the general capability.** | Write "the plugin tells your agent when to use memory". Capitalize it only for a stored Memory. |
| **Describe a Memory as a note, not a lesson or a piece of knowledge.** | Write "A Memory is one note that your agent saves in a Knowledge Index". Use "note" everywhere the docs name what is saved as a Memory, including overview pages and alt text, so a reader meets one word for it. "Knowledge" defines the term with the name of the Index that holds it, so it explains nothing. Verbs such as "teach" and "remember" stay, because they describe what the reader does, not what is stored. |
| **Never use "Hive" for an Index, or "Index" for a Hive.** | A Hive is the workspace with one MCP endpoint. An Index is one store of content inside a Hive. Older releases used "Hive" for what is now an Index, and only the glossary's older-names section should mention that meaning. |
| **Call the product NeoHive, never HiveMind or MemVec.** | Those older names survive only inside the code, in API headers, table names, and `MEMVEC_` variables. A reader who sees them cannot tell whether they are reading about the same product. |
| **Link the first mention of each NeoHive term on a page to its glossary entry.** | Readers often arrive on a page from search, so they might not have read the page that defines a Hive or an Index. Link the term to its glossary entry, for example `[Hive](concepts/glossary.md#hive)`. GitBook shows a preview of the entry when the reader hovers over the link, so the reader gets the definition without leaving the page. Link only the first mention on each page. Google's cross-references rule says not to link the same destination twice on one page, because each extra link adds a decision for the reader. Do not also define the term beside the link, such as "(your team's NeoHive workspace)" or a sentence that says what an Index is: the hover preview already gives the definition, and repeating it on every page of a section makes each page longer for readers who know the term. A section defines its terms once, on its first page. The Index kinds count as separate terms, so "Code or Documentation Index" links both: `[Code](glossary.md#code-index) or [Documentation Index](glossary.md#documentation-index)`. Do not link the terms on `concepts/hives-indexes-memories.md`, which defines them itself. Skip a mention in a heading, image alt text, code, or a bold interface label, where a link does not work or changes how the label looks. Link the first mention in ordinary text instead. |
| **Write tool names exactly as the agent shows them, in code font.** | For example, `memory_recall` and `/neohive:load-context`. A reader copies these, and any change in spelling breaks the copy. |

## Consistency (Must Follow)

| Rule | Explanation |
| --- | --- |
| **Describe each fact the same way on every page.** | For example, every page says NeoHive keeps your content "on the machine it runs on". When two pages describe one fact in different words, the reader wonders whether they mean different things. |
| **Give an agent its own tab only when its content differs.** | Google's procedures guide uses tabs to separate different methods and warns that repeating alternatives confuses readers. When two agents would get the same text, put them in one tab named for both, such as **Cursor and Codex**. Split the tab when their content starts to differ. Order tabs as on the Install page: Claude Code, Cursor, Codex, then apps with no plugin. Every page with agent tabs also covers agents that have no tab, in an **Other MCP apps** tab or a closing line. Tabs hold the same task for different agents, so a different task, such as adapting a plugin, gets its own heading instead of a tab. |
| **Give services and agents as examples in definitions and summaries.** | Write "connections, such as a GitHub or GitLab token", not "the GitHub and GitLab connections". A closed list is wrong the day another connector or agent ships. Steps and settings that apply to one service or agent keep naming it, in one tab per agent. |
| **Title a section by what NeoHive does, then state the limits in the body.** | Write "What stays on your machine", and then list the outbound calls under it. A heading such as "What leaves your machine" reads as the opposite of the promise on the Welcome page, even when the body is accurate. |
| **When you change how the docs say something, search every page and image for the old wording.** | Check page text, headings, `description:` frontmatter, alt text, and the text inside SVG files in `.gitbook/assets/`. Old wording left in one place makes two pages disagree, and the reader cannot tell which page is right. |
| **Match the public website's wording wherever the website is accurate.** | For example, describe NeoHive as "a self-hosted memory that your team's coding agents share", as `https://www.neohive.ai/` does. Readers often arrive from the website, and different words for the same product make them wonder whether the docs describe the same thing. Keep the docs' own capitalization of Hive, Index, and Memory even though the website writes "hive". |
| **Never copy a website claim that the docs or the product contradict.** | Check each claim against the docs and the source code first. The docs describe what NeoHive does today. A false security claim, such as "makes no external requests", can lead a reader to deploy NeoHive somewhere it is not safe. Report the claim to the website's owner instead of repeating it. |
| **State only facts you can check, and do not overstate them.** | Write "NeoHive encrypts the token in its database", not "NeoHive never stores your token in plain text", when each HTTPS clone keeps the token unencrypted in its git config. If neither the docs nor the source code confirms a fact, leave it out. A reader acts on every claim, and an overstated one fails them at the worst moment. Avoid "never" and "always" in security and privacy claims. Write "NeoHive keeps your content on the machine it runs on", not "Your content never leaves the machine". Google's excessive claims guide asks for wording that describes what the product does, because an absolute claim becomes false the day one exception ships. |
| **Send readers who need a license to the NeoHive team's request form, not to an email address.** | Write "request a license from the [NeoHive team](https://www.neohive.ai/download/)". The form on that page is where people request an access key, so every page names one way to get a license. Keep `hello@neohive.ai` for support requests, such as sending a diagnostics bundle. When you quote an error message that contains the email address, quote it exactly, and put the link in the fix instead. |

## Procedures and instructions (Must Follow)

| Rule | Explanation |
| --- | --- |
| **Use a numbered list for any task with more than one step.** | Numbers let the reader keep their place after they switch to the app and back. A GitBook stepper counts as a numbered list. |
| **Put one action in each step.** | Two actions in one step get one of them skipped. |
| **Put the goal or condition before the action.** | Write "To delete an Index, click **Delete Index**", not "Click **Delete Index** to delete an Index". The reader needs to know whether the step applies to them before they act. |
| **Start each step with a verb.** | Write "Click **Save**", not "The **Save** button should now be clicked". |
| **Keep optional actions out of numbered steps.** | A numbered list reads as a sequence to finish, so an optional step in it gets done by readers who did not need it, and a later step ends up depending on it ("If you added files in step 4..."). Put an optional action in a sentence or a hint: before the list when the reader needs it before a step, or after the list when it changes the finished result. |
| **Name the place in the dashboard, not its address, in navigation steps.** | Write "In the dashboard, open your Hive", not "Open your Hive at `http://localhost:3577`". The address is wrong for a teammate on a shared server or anyone who set `NEOHIVE_PORT`, and it opens the dashboard home, not the page the step names. Give the address once, where the reader first opens the dashboard, with "by default". Commands and config examples keep the address, because the reader types or copies it. |
| **Say why a required step is needed when it looks skippable.** | Add one sentence that names what fails without it, for example "If you leave setup without clicking the **Open** button, NeoHive deletes the Hive." A reader who thinks a step is optional skips it, and the later step that depends on it fails with no clue why. |
| **Say what the reader sees when a step succeeds.** | For example: "NeoHive opens the new Index page." Without a result, the reader cannot tell whether the step worked. |
| **Introduce every list and table with a complete sentence.** | For example: "To add a repository, do the following:" or "The following table shows what to add for each kind of app:". A list or table with no lead-in sentence starts without context, and a heading alone does not count. Google's tables guide asks for the same, ending the sentence with a colon when the table follows it directly. Card tables used for navigation are the exception, because each card already says where it goes. |
| **Show the command or value a step asks the reader to use.** | Write "Run the command that setup shows. The command looks like this:" followed by the command, not only "Copy the command that setup shows". The reader can check that they copied the right thing, and a reader without the app open can still follow the page. |
| **Keep an example when it shows the reader how to do something. Cut it when the task does not need it.** | On a page that teaches how to use NeoHive, such as a walkthrough or a page about phrasing requests, keep concrete example prompts even when they name a specific codebase. "Where do we handle payment retries?" shows how to phrase a request, and readers adapt it to their own code. On a page where the reader only needs to finish a task, such as installing or connecting, cut a codebase-specific example that the task does not use, because the reader cannot use it and it only adds length. Before you remove an example, say what it shows the reader, and keep it if nothing else on the page shows that. |
| **Do not name a button that the screen already explains.** | When a screen says what its only button does, as the license screen does with **I Understand**, write the goal instead: "Read and accept the license." Naming the button tells the reader nothing the screen does not, and a step that repeats the screen word for word reads as generated text. Name a button when the reader has to pick it out from others, such as **Start setup** or **Fetch repositories**. |
| **Do not list the clicks that move a wizard forward.** | Leave out steps such as "Click **Continue**" or "Click **Next**". A reader who has filled in a screen sees the button that moves on, so the step adds length without information. A list of eleven steps also makes a five-minute task look long. Keep a forward button only when it does something the reader must know about, such as creating data that later steps depend on. |
| **Refer to wizard screens by the name the screen shows.** | Write "In **Name Hive**, enter a name for your Hive", using the section title from the app. The name lets the reader match each step to what they see and find their place after a break. Combine the actions on one screen into one step, such as "In **Configure first Index**, select **GitHub**, paste your token, and then select your repository." This is the one exception to one action per step, because the screen already groups the actions. |
| **Do not make the reader add or explain what the app already provides.** | When the dashboard's command already includes a flag such as `--scope project`, show it in the command and move on. Explain why the flag matters on the page that owns the topic. A step that explains a setting the reader does not have to touch reads as a task to do and slows them down. |

```text
To add a repository to a Hive, do the following:

1. Open your Hive.
2. Next to Indexes, click +.
3. Select GitHub or GitLab.
4. Under Content type, select Code.
5. Click Create Index.

NeoHive opens the new Index page and starts the first sync.
```

## Interface text and formatting (Must Follow)

| Rule | Explanation |
| --- | --- |
| **Put interface element names in bold, spelled exactly as they appear on screen.** | Write "Click **Trigger sync**". Keep the app's spelling and capitalization even when it breaks another rule in this guide. If the label in the doc does not match the screen, the reader cannot find the button. |
| **Click buttons and links. Select options.** | This follows Google's word list. Write "Click **Start setup**" for a button, a link, or a tab, and "Select **GitHub**" or "select your repository" for an option the reader picks from a set, such as a card, a radio button, a checkbox, or a list entry. To decide, check the control in the app: a plain button gets "click", and a choice that stays marked after the reader picks it gets "select". Do not write "click on". Using one verb for both hides whether the reader is acting now or making a choice that a later button confirms. |
| **Leave the ellipsis out of a UI label.** | Write **Share Index**, not **Share Index…**. This follows Google's UI elements rule. The ellipsis tells a dashboard user that a dialog opens; in the docs it only makes the label look cut off. Name placeholder text by its field, such as "the search box", instead of quoting it. |
| **Name an icon in words, with the glyph in parentheses.** | Write "the three-dot menu (⋮)", not "the ⋮ menu". A screen reader and browser search cannot use a bare glyph, and an icon has no label to quote. |
| **Do not describe an element by its position or color.** | Write "Click **Export**", not "Click the blue button on the right". Layouts change between screen sizes, and readers using screen readers or who cannot see color get nothing from the description. If an element has no label, name what it is, such as "the bell icon". |
| **Do not describe a disabled or "Coming soon" element on a task page.** | When the screen already labels an option **Coming soon** and the reader cannot select it, the screen has told them everything. A sentence repeating it interrupts the task. Mention an option that is not available yet only on the page a reader checks to find out whether it exists, such as the list of data sources. |
| **Document only what the reader can see, set, or act on.** | Nothing internal-only goes in the docs. That covers dashboard text, command output, slash commands, MCP tools, endpoints the reader calls, environment variables they set, files they can open, and hosts they can block. Leave out database tables and columns, source file paths, function names, migration numbers, internal job names, and ranking or chunking internals. A reader cannot find or change any of these, so the text costs reading time and goes stale with the next refactor. A security or backup fact stays when the reader needs it for a decision, written as what they can observe, such as where a file lives. Google's guide has no matching rule, so this one is a house rule stricter than Google. |
| **Do not document a bug or an inconsistency in NeoHive itself.** | For example, when a plugin's own description claims a hook runs and none does, report it to the team that owns the plugin. Documenting the bug makes the docs explain a mistake instead of the product. |
| **Do not use older product names in user docs.** | Readers of the current release never saw them. When an upgrade note is needed, put it on a Reference page. |
| **Do not document how a feature works until readers can use it.** | A feature that is gated or shows **Coming soon**, such as Jira, gets one line on the page that lists what exists (the data sources list) and nothing anywhere else. Leave its fields, tokens, checks, network calls, and stored data out of every other page, security and reference pages included. A reader cannot act on them, and they read as a promise the product does not keep yet. When the feature ships, document it then, from the released code. Google's guide says the same: avoid documenting future features, even in innocuous ways. |
| **Use sentence case for titles and headings.** | Write "Connect a repository", not "Connect A Repository". Sentence case is easier to read and matches how labels appear in the app. This includes the section titles in `SUMMARY.md`. |
| **Start a task title or heading with a verb in its base form.** | Write "Expose NeoHive beyond your network", not "Exposing NeoHive beyond your network". Google's headings rule reserves the base form for task pages, and an "-ing" title reads as a concept page, so a reader scanning the menu for something to do skips past it. Concept titles stay noun phrases, such as "What stays on your machine". |
| **Keep page titles and navigation titles the same.** | When you change a page's `# H1`, change its entry in `SUMMARY.md` and the text of every link to it. A reader who follows a link expects to land on a page with the same name. |
| **Use code font only for text the reader types or reads literally.** | This covers commands, file names, environment variables, and values to enter, for example `config.json`. Code font on ordinary words makes them look like something to type. |
| **Put text the reader copies or types, such as a prompt, on its own line in a `text` code block.** | Write "Ask your agent:" and then the prompt in its own block, not "Ask your agent: `List my NeoHive Indexes.`" on one line. A block shows exactly where the text starts and ends, and GitBook gives it a copy button. Use inline code for text the sentence only refers to, such as an error message the reader sees or a label, and for a short value inside a sentence, such as "enter `config-management` in **Key name**", which is the form Google's code-in-text guide uses. Inside a table cell, use inline code, because a block cannot go there. Do not put a prompt in quotation marks or a blockquote. |
| **Give every fenced code block a language.** | Use `bash`, `json`, `toml`, `text`, and so on. Without a language, GitBook shows no syntax highlighting. |
| **Introduce every code block with a sentence that ends in a colon, and say what the command does.** | Write "To start the setup wizard, run the following command inside Claude Code:" or "Clone the plugin into Cursor's local plugins folder:" directly before the block. Google's procedures guide says to avoid a bare "Run the following command:", because it tells the reader to act without saying why. A block with no lead-in sentence, or one after an unrelated sentence, leaves the reader guessing what to do with it and where to run it. If a note comes between the sentence and the block, end the sentence with a period instead. |
| **Indent a code block that belongs to a numbered step by three spaces.** | The indent keeps the block inside the step. Without it, the block ends the list, GitBook restarts the numbering, and the step reads as if it had no command. |
| **Never put a secret in an example that writes a file the reader commits.** | Use a variable that the tool fills in at run time, in single quotes so the shell does not fill it in first: `'Authorization: Bearer ${NEOHIVE_TOKEN}'`. A token typed into a command that writes `.mcp.json` lands in a file the docs tell teams to commit, and anyone with the repository can then use it. |
| **Use the serial comma.** | Write "files, folders, and links". Without the last comma, the final two items can read as one item. |

## Links and images (Must Follow)

| Rule | Explanation |
| --- | --- |
| **Introduce a cross-reference with "For more information, see".** | Write "For more information, see [Licensing](licensing.md)." When the reason to follow the link is not clear from the paragraph, name it: "For more information about the scopes each token needs, see [Add a connection](...)." This is Google's cross-references wording. Do not write "as [page] explains", "[page] shows how", "To learn more, see", or "For details, see". Mixing patterns makes every link read a little differently, and a sentence that makes the link its subject hides the link inside the explanation. When the link is the next action for the reader, start with the goal instead: "To connect a different agent, see [Cursor](cursor.md)." The phrase is a pattern, not a find-and-replace: build the "about" clause from the words of the sentence before it, so the reference continues the paragraph. A bare "For more information, see" after a sentence on another subject leaves the reader guessing what the link adds. Two references in a row read as a list, so first say what links them, then give both links in one sentence: "A GitHub or GitLab token needs the right scopes, and an uploaded file needs a supported type and size. For more information about scopes, see [Add a connection](...), and for file types and size limits, see [Supported file types](...)." |
| **Make link text describe where the link goes.** | Write "Read about [sharing an Index](https://example.com)", not "[Click here](https://example.com)". Screen reader users often move from link to link, and "click here" tells them nothing. |
| **Add alt text to every image.** | Describe what the image shows that matters to the task, for example "The Hive page with the Indexes list and its + button highlighted". Alt text follows every rule in this guide, including NeoHive terms and the serial comma. Readers who cannot see the image otherwise miss the information. Keep alt text to 155 characters or fewer, as Google's images guide asks, because a screen reader reads the whole text aloud before the reader can move on. Introduce each image with a sentence that ends in a colon, such as "The following diagram shows the path each request takes:", and put any detail that does not fit in the alt text into the page text. |
| **Never put information only in an image.** | Every instruction in a screenshot or diagram must also appear in the text. Images go out of date, cannot be searched, and cannot be translated. |
| **Make every diagram by following `internal/diagram-guide.md` in the `NeoHiveAI/docs` repository.** | That guide sets the canvas, header, logo, colors, type, shapes, and the overlap rules, and it lists the checks to run before you commit. Diagrams made without it drift apart, and a reader moving between pages stops trusting what a color or a dashed line means. |
| **Commit a new image in the same commit as the page that uses it, or earlier.** | GitBook imports a page when its commit arrives. If the image file is not there yet, the image can stay broken on the site even after a later commit adds the file. |
| **Add a "Next step" section only when the reader should skip ahead of the menu.** | GitBook already shows **Previous** and **Next** buttons in menu order on every page. A "Next step" section that names the same page repeats the button. One that names a different page contradicts it unless it says why. When the reader should skip pages, for example after the Quickstart, name the pages to skip and the page to go to: "You have installed NeoHive and connected Claude Code, so you can skip **Install NeoHive** and **Connect your agent**." |
| **Make every card in a card table clickable.** | Add a hidden link column to the table: `<th data-hidden data-card-target data-type="content-ref"></th>`, with one link to a page in each row. A card without that column looks clickable but does nothing when selected, and readers think the site is broken. |
| **Link each card to the page that explains what the card describes.** | A card that says "Knows your codebase" opens the page about how NeoHive finds code. Do not link two cards on one page to the same page, because the second card then offers nothing new. |
| **Use six cards in a card table, or another multiple of six.** | GitBook shows three cards per row on a wide screen and two on a narrower one. Only a multiple of six fills every row at both widths. Three cards leave one card alone on the second row at two per row, and four cards leave one alone at three per row. A card alone on a row looks like a mistake. |
| **Give every card an icon, and put related cards next to each other.** | Use a Font Awesome icon in the first column, for example `<i class="fa-rocket">:rocket:</i>`. A table where some cards have icons and others do not looks unfinished. Order cards so the ones about the same subject sit side by side at both three and two cards per row, because readers scan a row as one group. |
| **Do not put a link or a call to action inside a card's text.** | The whole card is already a link, and a link inside a link behaves differently in each browser. Do not add "Select this card to learn more" either. Every card is clickable, so the sentence adds nothing, and one card that says it while the others do not makes the set look inconsistent. Write every card in one table in the same pattern, in one or two sentences, for example each one stating what NeoHive does. |
| **Do not copy the whole menu onto an overview page.** | The sidebar already shows every section on every page. Pick the few pages a new reader needs first. A copied menu goes out of date the first time `SUMMARY.md` changes, and nothing warns you. |

## Notes and warnings (Must Follow)

Use a callout only when the reader must not miss the information. Too many callouts teach readers to skip all of them.

Do not use a callout for emphasis or a side note. Rewrite that text as a plain sentence in the paragraph it belongs to.

| Label | GitBook style | Use it when |
| --- | --- | --- |
| **Note** | `{% hint style="info" %}` | The information is useful but not required to finish the task. |
| **Caution** | `{% hint style="warning" %}` | The action can cause a problem the reader can fix, such as a sync that skips some files. |
| **Warning** | `{% hint style="danger" %}` | The action can cause a problem the reader cannot undo, such as deleting a Hive or restoring over existing data. |
| **Check** | `{% hint style="success" %}` | The reader can confirm that a task worked. |

Put a caution or warning before the step it applies to, not after. A reader who has already performed the step cannot use the warning.

## Documenting errors (Must Follow)

| Rule | Explanation |
| --- | --- |
| **Quote the error exactly as NeoHive shows it, in code font.** | Readers search the docs by pasting the message. A paraphrased message never matches their search. |
| **Say what caused the error, in plain words.** | Write "NeoHive could not reach GitHub", not "upstream unavailable". The error text alone gives the reader nothing to act on. |
| **Say what the reader can do next.** | For example: "Check the token on the **Data Sources** page, and then click **Trigger sync**." An explanation without a next step leaves the reader stuck. |
| **Do not blame the reader.** | Write "The token has expired", not "You entered an expired token". |

## Common words to replace (Quick Reference)

| Avoid | Use |
| --- | --- |
| utilize | use |
| initiate, commence | start |
| terminate | end, stop |
| facilitate | help |
| prior to | before |
| in order to | to |
| click on, hit | click (for a button or link), select (for an option) |
| via | through, by using |
| type (a value into a field) | enter, because the reader might paste the value |
| once (meaning after) | after |
| admin | administrator, unless you quote an on-screen label |
| config (in ordinary text) | configuration. Keep `config` in code font when it names a file or command, such as git config |
| point to (meaning give a path) | set, give. Google keeps "point to" for moving the mouse pointer |
| a server with a Hive (meaning it has one) | a server that has a Hive |
| e.g., i.e., etc. | for example, that is, and so on |
| simply, just, easy | (remove) |
| please | (remove) |
| above, below (for page location) | earlier, later, or a link |
| may (for something that might happen) | might, or can for something the reader is able to do |
| today, currently, now (for what NeoHive does) | (remove), because the docs always describe the current product |

## Before you publish (Quick Reference)

| Check | How to check |
| --- | --- |
| **Read every sentence aloud.** | If you run out of breath or stumble, split the sentence. |
| **Every sentence is complete.** | Each one needs a subject and a verb. |
| **Every term is explained or common.** | Ask whether a new user would know the word. |
| **Every procedure is numbered.** | Each step starts with a verb and holds one action. |
| **Every interface label matches the screen.** | Compare each bold label with the app, letter for letter. |
| **Every image has alt text.** | No step exists only in an image. |
| **Every paragraph makes one point.** | The first sentence states the point, and each later sentence follows from it. A run of separate facts is a list, not a paragraph. |
| **No common term is explained.** | Search for definitions of general terms, such as "Apple Silicon, the" or "Docker, a". Cut them, and keep only NeoHive's own terms, linked to the glossary. |
| **Every prompt the reader types sits in its own `text` code block.** | Search for a colon followed by inline code, such as "Ask your agent: `", and for prompts in quotation marks. Table cells are the only place for an inline prompt. |
| **No topic is explained twice.** | Look the topic up in `internal/topic-owners.md`. If another page owns it, cut your text to a one or two sentence summary and a link. Update the map when you add, move, rename, or delete a page. |
| **Each NeoHive term is linked once, at its first mention.** | Hive, Index, Memory, Shared Index, each Index kind, and MCP link to the glossary on first mention only. Other known abbreviations stay plain. |
| **Every claim can be checked.** | Each fact appears in the docs or the source code. A website claim that the docs contradict stays out. |
| **Every diagram passes the checks in the diagram guide.** | Run the checks at the end of `internal/diagram-guide.md`, including rendering the SVG in a browser. |
| **New images are committed no later than their page.** | Put the image in the same commit as the page that uses it, or in an earlier one. |
| **Every example earns its place.** | On a teaching page, each example shows the reader how to do something. On a task page, every example is something the reader uses to finish the task. |
| **Every fact is something the reader can see, set, or act on.** | For each table name, code path, or internal mechanism on the page, ask where the reader would ever meet it. If nowhere, cut it. |
| **No page explains a feature readers cannot use yet.** | Search the page for the name of each gated or **Coming soon** feature, such as Jira. Only the data sources list can mention one. |
| **No page has an em-dash.** | Search the page for the em-dash character. Replace each one with a colon, a comma, parentheses, or a new sentence. |
| **No introduction talks about the page.** | Search the page for "This page", "this article", and "The steps that follow". Rewrite each sentence so it opens on the topic. |
| **No page has a semicolon in its prose.** | Search the page for `;` outside code. Replace each one with a comma, a colon, or a new sentence. |
| **No list or table sits directly after another.** | Check the page in a preview, and look for runs of bullets or callouts. A sentence connects each list or table to the next. |
| **The page reads like its type.** | Find the page in [Page types](#page-types-must-follow). An overview page reaches its cards in the first screen. A concept or task page has not been cut down to bullets to look like an overview page. |
