# Changelog

What changed in each Multilo release, newest first. The same notes, with pictures, are at [multilo.com/changelog](https://www.multilo.com/changelog), which also has an [RSS feed](https://www.multilo.com/changelog/rss.xml).

## 2027-01-01

**Flagship models are now on Max and Ultra**

Our five largest models are now included with **Max** and **Ultra** only. They are no longer part of Pro+, Business or Enterprise. Large models use credits much faster, so this helps the credits on those plans last longer. Prices and monthly credits are the same.

### Changes

- **Now on Max and Ultra:** Claude Fable 5.2, Claude Opus 5.6, GPT-6.3 Astra, Gemini 4 Carbon and Gemini 4 Neon. Older versions of these models moved too.
- **Still on Pro+:** every other model, including Claude Sonnet 5.6, GPT-6.2 Sol, GPT-6.1 Terra, Gemini 4 Hydrogen, Gemini Helium, Gemini 3.8 Flash, Kimi K3.1 Pro, GLM 5.3 Flash and Grok 4.7.
- **Your chats carry on.** If a chat uses a model that is no longer in your plan, it continues with one that is, and Multilo tells you which.
- **Free and Pro are unchanged.**

To see the models in your plan, open the model menu under the chat box and choose **Advanced**.

[Read on multilo.com](https://www.multilo.com/changelog/flagship-models-max-ultra)

## 2.0.206 (2026-12-31)

**Side chat, Projects page, from draft to journal**

Ask a quick question beside a running chat, see every project on one page, and get help from the first draft to the journal's decision. Multilo is also faster, most of all on slower computers.

### Ask on the side

A **Side chat** answers a quick question about a chat without interrupting it or adding to it. Open it with `/btw`, with ⌘; (Ctrl+; on Windows), from the **+** menu beside a document, or from text you select in a reply. It can read your files but never changes them.

### All your projects on one page

**Projects** shows every project as cards or a list, with a search box. Give a project a description, an emoji and a colour.

### From draft to journal

- `/submit` helps you choose a journal, collects its rules and prepares the files it asks for.
- `/reviewer-response` now goes from the decision letter to a checked answer.
- `/research-proposal` now checks your funder's rules first, when you name one.
- `/latex` turns Word and Markdown into LaTeX, explains errors and packs files for arXiv.
- **Check references**, **Check a claim** and **Conference poster** are in a new chat under **Show more → More**.

### Papers Multilo remembers

Multilo records the papers it reads in your project, with their findings, exact quotes and page numbers, for later chats to use.

### Improvements

- **Speed:** very long documents respond faster, panels move more smoothly, and big folders no longer slow the window.
- **Library indexing** is gentler. With 4 GB of memory, papers are indexed only when you add them, search or ask.
- **Permission cards** say in plain words what a connector will do and where. Long commands and edits open in full, and hidden characters are shown.
- **Analysis** can check whether a paper's numbers agree, work out a sample size, and work with interviews and survey answers.
- **Word files:** compare two versions, or join chapters into one.
- **New connectors:** IBISWorld, Midpage, Padlet, Lucid, n8n and Lyssna.
- **Stop** before a reply begins puts your message back in the box, ready to change.
- **Chats cut off by a crash or a restart** in the last day go on by themselves, and use credits as usual.
- **Long pasted text** goes in as an attachment. Press ⇧⌘V (Ctrl+Shift+V) to paste the words themselves.
- **Archived chats** are kept until you delete them, and search finds them.

### Fixes

- Fixed chats using more credits than needed after you closed and reopened Multilo.
- Fixed very long PDFs and big pasted tables freezing the window.
- Fixed exports that lost pictures or cut off wide tables.
- Fixed unsent messages and unsaved notebook changes being lost.
- Fixed Enter allowing an action when "No" was selected on a permission card.
- Fixed wrong page numbers in PDFs that start with empty pages.
- Fixed Multilo not opening on some Windows PCs where another program had changed folder permissions.

### Changes

- **A new chat shows only the message box.** **Show more** brings back Cite as you write, Find papers and More.
- **Project, model and mode** are now in a row under the message box.
- **The Worktree switch is now in the Local menu** under the message box. It gives a chat its own copy of a Git project.
- **The Deep model level is now called Expert.** It works the same way.
- **The small copy of the page** beside a document starts closed. Click the lines at the right edge to open it.
- **Figures from your papers** are no longer collected in the background, and `/figures` is gone.

[Read on multilo.com](https://www.multilo.com/changelog/side-chat-projects-page-draft-to-journal)

## 2026-12-27

**Grok 4.7**

Grok 4.7 is now available in Multilo on Pro+, Max and Ultra. Open the model menu under the chat box, choose **Advanced** and pick **Grok 4.7**.

It suits long, multi-step work such as data analysis and checking a draft against its data. It can read images as well as text. Choose **Low**, **Medium**, **High** or **Extra high** thinking; Medium is the default. It uses many more credits than Luna or GLM 5.3 Flash, so pick it for harder tasks.

Grok runs on servers in the United States. Your prompt and the context it needs are sent there when you use a Grok model.

[Read on multilo.com](https://www.multilo.com/changelog/grok-4-7)

## 2.0.200–2.0.205 (2026-12-26)

**Project panel, better memory, your writing style**

Each chat now has a **Project panel** for its instructions, connectors, files and memory, and Multilo can learn how you write. After you update, an untitled document you closed or saved in the last 30 days may reappear once. If so, just close it.

### Everything about a project in one panel

Once a chat has started, click the **Project panel** button at its top right:

- **Instructions:** what Multilo should always know, **For this project** or **For all projects**.
- **Connectors:** the apps you've connected.
- **Outputs:** files this chat made or changed, except code.
- **Memory:** what Multilo remembers about the project and about you. `/memory` opens it too.

### Memory you can see and edit

- **Memory updated** appears in the chat when something is saved. Open it to edit or delete the note.
- **What you ask Multilo to remember** reaches your next chat and is saved in the right project.
- **Settings → Personalization** has the memory switches, **Manage memory** and **Delete all memory**.

### Writing that sounds like you

In **Settings → Personalization**, click **Set up** beside **Your writing style**. Multilo learns from documents you wrote and uses your style when it writes for you. Turn it off with **Reference my writing style**.

### Chats that work together

Chats in the same project can read and message each other. Ask one to check what another found, or to start a new chat and report back when it's done.

### Improvements

- **Sources** open in their own tab beside your writing.
- **Paper search** can list a researcher's publications, search Europe PMC and find registered clinical trials.
- **Links in Markdown files** are updated when you move or rename a file. Turn this off in **Settings → General → Files**.
- **Copy link** in a Markdown page links to a heading or the exact words you selected.
- **A usage ring** beside your account name shows how much of your plan's credits you've used.
- **Scheduled tasks** can each have their own effort level and mode, and show **Waiting for you** when they need an answer.
- **`/loop` on a timer** [stops itself](https://docs.multilo.com/agents/loop) when there is nothing left to do.
- **Send feedback** is in the chat's **⋯** menu, or type `/feedback`.
- **Security:** a Word file made to freeze the app no longer can.

### Fixes

- Fixed Multilo running out of memory in long sessions with many helper agents or browser pages.
- Fixed unsaved untitled documents not coming back after a restart.
- Fixed messages sent while a chat was working disappearing from the chat.
- Fixed Python failing on Windows PCs that had only the Microsoft Store placeholder.
- Fixed a crash when the payment window closed.
- Fixed dropdown lists that were hard to read in dark mode on Windows.

### Changes

- **Bypass permissions asks far less.** It now asks only before a command that plainly wipes a whole drive or your home folder, or when your own rule says to ask. Other deletes run without asking.
- **Folder trust is asked once,** when you open an existing folder. In Bypass, the folder is trusted without asking until you quit.
- **Instructions moved** from **Customize** to the Project panel, and **Settings → Memory** is now **Personalization**.
- **A project's `.multilo` folder is hidden in Files.** Show it from **Settings → General → Files**.
- **The author voice, research integrity and output style boxes are gone.** What you wrote for all projects is now at the end of your instructions for all projects.
- **The browser extension is now called Multilo in Chrome,** under **Settings → Browser**.

[Read on multilo.com](https://www.multilo.com/changelog/project-panel-memory-writing-style)

## 2026-12-25

**GLM 5.3 Flash**

GLM 5.3 Flash is now available in Multilo. To use it, open the model menu under the chat box, choose **Advanced** and pick **GLM 5.3 Flash**. It works in the current version of the app.

### What it's for

GLM 5.3 Flash is an open model from Z.ai. It suits long documents, checking numbers and everyday research, and uses far fewer credits than Kimi K3.1 Pro for the same amount of text.

- **Images:** it can read images you attach and images in your project, as well as text.
- **Thinking levels:** choose **Low** for quick answers, **High** for most work or **Max** for the hardest problems. High is the default.

Included with **Pro+**, Max and Ultra.

### Where it runs

GLM 5.3 Flash runs on servers in the United States, hosted by Fireworks AI. Your prompt and the context it needs are sent there only when you use a model hosted by Fireworks AI. The [Privacy Policy](https://www.multilo.com/privacy) lists every AI provider and what it receives.

[Read on multilo.com](https://www.multilo.com/changelog/glm-5-3-flash)

## 2026-12-24

**Kimi K3.1 Pro**

Kimi K3.1 Pro is now available in Multilo. To use it, open the model menu under the chat box, choose **Advanced** and pick **Kimi K3.1 Pro**. It works in the current version of the app.

### What it's for

Kimi K3.1 Pro is an open model from Moonshot AI. It suits long documents, coding and research tasks with many steps.

- **Pictures:** it can read images you attach and images in your project, as well as text.
- **Thinking levels:** choose **Low** for quick answers, **High** for most work or **Max** for the hardest problems. High is the default.

Included with **Pro+**, Max and Ultra.

### Where it runs

Kimi K3.1 Pro runs on servers in the United States, hosted by Fireworks AI. Your prompt and the context it needs are sent there only when you use a Kimi model. The [Privacy Policy](https://www.multilo.com/privacy) lists every AI provider and what it receives.

[Read on multilo.com](https://www.multilo.com/changelog/kimi-k3-1-pro)

## 2026-12-22

**Claude Opus 5.6, Sonnet 5.6 and Gemini Helium**

Four new models are now available in Multilo. The models included with Pro have also changed. To pick a model, open the model menu under the chat box and choose **Advanced**.

### Claude Opus 5.6

Anthropic's newest Opus model, for long-running work across many steps and files. It replaces Claude Opus 5.5 in the model menu and uses the same credits. Included with **Pro+**, Max, Ultra, Business and Enterprise.

### Claude Sonnet 5.6

Anthropic's newest Sonnet model, balancing speed and quality for everyday work. It replaces Claude Sonnet 5.5 and uses the same credits. Included with **Pro+**, Max, Ultra, Business and Enterprise.

### Gemini Helium

A new Google model for everyday tasks and large amounts of work. Included with **Pro+**, Max, Ultra, Business and Enterprise.

### Gemini 3.5 Flash-Lite

A fast, low-cost Google model for quick questions and reading documents. Included with **Pro**, Pro+, Max, Ultra, Business and Enterprise.

### Changes

- **Pro now includes three fast models:** GPT-6 Luna, Claude Haiku 5.5 and Gemini 3.5 Flash-Lite. They use far fewer credits, so a month's credits go further. The price and the monthly credits are the same.
- **Larger models are part of Pro+ and higher plans.** Since 20 December, that includes the Claude Sonnet models, GPT-6.2 Sol, GPT-6.1 Terra, Gemini 4 Hydrogen and Gemini 3.8 Flash.
- **The Deep and Max levels now run on GPT-6 Luna** and use far fewer credits. To use a larger model, pick it under **Advanced**.
- **Older versions left the model menu:** Claude Opus 5.5, Claude Sonnet 5.5 and Gemini 3.6 Flash. If your plan includes them, chats already using them keep working.

[Read on multilo.com](https://www.multilo.com/changelog/claude-opus-5-6-sonnet-5-6-gemini-helium)

## 2026-12-13

**GPT-6.3 Astra and Gemini 4 Neon**

Two new models are now available in Multilo. Pick one from the model menu under the chat box.

### GPT-6.3 Astra

OpenAI's newest top model, for complex coding, visual design and research. Levels go from **Low** to **Max** (Medium by default). It replaces GPT-6.2 Astra in the model menu and uses the same credits. Included with **Pro+**, Max, Ultra, Business and Enterprise.

### Gemini 4 Neon

A new Gemini 4 model for fast coding and agent work from start to finish. Levels go from **Low** to **Extra high** (Medium by default). It uses fewer credits than Gemini 4 Carbon. Included with **Pro+**, Max, Ultra, Business and Enterprise.

The model menu shows what each model costs before you pick it.

### Changes

- **Gemini 4 Argon retires on 15 December.** Google is retiring it, so chats that use it move to **Gemini 4 Carbon**. It's no longer in the model menu.
- **Gemini 4 Carbon now uses twice the credits it did,** after Google raised its price on 1 December.
- **Gemini 3.8 Flash and Gemini 3.6 Flash use twice the credits from 1 January,** when Google's price change for them takes effect.

[Read on multilo.com](https://www.multilo.com/changelog/gpt-6-3-astra-gemini-4-neon)

## 2.0.198–2.0.199 (2026-12-12)

**Terminals per chat, Beta channel, version history**

Each chat now has its own terminals, you can try new versions early on the Beta channel, and your pages keep a version history you can restore from.

### Try new versions early with Beta

**Settings → General → Software updates → Release channel** now lets you choose **Stable** or **Beta**. Beta gets each new version first; Stable gets the same build once it has been tried. Organisations can set the channel for everyone.

### A full terminal in every chat

- **Each chat has its own terminals,** opened in that chat's folder.
- **Split terminals** side by side, and terminal tabs come back after a window reload.
- **Click a file path** in the terminal to open it in the editor.
- **Your own shell,** signed in as you. Ctrl+` opens and closes the terminal on every platform.
- **The agent's commands** show only in the chat. Long ones run in the background, with your own aliases and shell functions.
- **Commands for you to run** come with a **Run** button instead of "type this in a terminal".

### Version history for your pages

Open a page's **Version history** to see it as it was at any point, what changed since, and **Restore this version**. Versions are kept for 30 days.

### Office previews go further

- **Word:** page, zoom and outline controls, tracked changes, comments and notes, with Word's own spacing and fonts.
- **PowerPoint:** a slide sorter, comments, sections and slideshow keys, closer to how PowerPoint draws slides.
- **Excel:** PivotTables and slicers, grouped rows and columns with +/− buttons, and right-to-left sheets. `.ods` files now show pictures, charts and conditional formatting.

### Smarter agent work

- **Plan mode** now works in phases: it explores the project, drafts a plan with a dedicated planning agent, reviews it and only then asks for your approval.
- **Replies use tables** when the content is tabular. Lists of papers come as a synthesis followed by a table.
- **Eight more research connectors** are built in.
- **The PDF skill** can fill in PDF forms, with every value shown whole inside its field.
- **Web pages are read by a separate reading agent,** which keeps a page's text apart from your chat.

### Improvements

- **Files changed on disk reload** quietly.
- **When a policy changes,** the app tells you, and organisation policy changes apply without a restart.
- **Very large documents** say when the rich view is off and why, and let you turn it on anyway.
- **In Approval mode,** the agent now asks before it creates, changes, runs or deletes a scheduled task.
- **Security hardening** across updates, extensions, packs, models and the Python setup.

### Fixes

- Fixed the window freezing for up to a second while a large spreadsheet opens in the preview.
- Fixed Multilo forgetting your GitHub access each time your sign-in renewed.
- Fixed an "update didn't finish" alert on Mac after an update was postponed because Multilo was still open. The update now installs quietly the next time you quit.
- Fixed the **Add another trigger** menu in scheduled tasks opening squashed over its button.
- Python setup no longer says "No Python 3 found" when something else went wrong; it shows the real reason.

### Changes

- **One notification stack** now holds every message and notice, and the app-wide "Working…" chip is gone.
- **The 1M context switch** is now each chat's own choice.

[Read on multilo.com](https://www.multilo.com/changelog/terminals-beta-channel-version-history)

## 2.0.195–2.0.197 (2026-12-09)

**Paper cards, retraction alerts, library access**

### Paper cards you can act on

When a chat answer cites a paper, its card now shows the year, citation count, authors, journal and DOI, with buttons in the footer:

- **Cite** adds it to your document.
- **Save** keeps it in your library.
- **PDF** opens the paper, with more ways to get it in its menu.
- **Ask** starts a question about that paper.
- **Citations & references** lists the papers that cite it and the papers it cites, sorted by most cited or most recent, with a **With PDF** filter. The agent can follow these lists too, to snowball a literature search.

### Warnings for retracted papers

Retracted papers are flagged wherever a paper appears, with the date and a link to the retraction notice, using data from Retraction Watch. Citing one asks you first, and a retracted source already in your document is pointed out. If you have a reason to cite it, **Don't warn me about this paper again** turns the warning off for that paper.

### Open paywalled papers through your library

- **Settings → Library → Library access:** choose your university library from a list of more than 500, or paste its resolver or proxy address (EZproxy).
- **On a paper's PDF menu:** **Library Lookup** finds it through your library, and **Open through your library proxy** opens the publisher's page signed in as your institution.
- **Save PDF to library:** when a PDF is open in Multilo's browser, one click saves it to your project, using the access you already have.

### Better paper search

- **More DOIs resolve,** including datasets and software on Zenodo, figshare and Dryad.
- **PubMed and the citation graph** keep working when the free services are busy, by falling back to Multilo's own access.
- **The paper-search skill is now called `find-papers`;** the old name still works. A skill the agent loads is now named in the chat.

### A tidier chat

- **The ⚙ button is gone:** Deep Research is now a switch in the model menu.
- **The `/` menu** shows command names only, with each description in a tooltip beside the highlighted row.
- **Back and Forward** now sit in the editor's tab strip and remember each group's own page history (⌘[ and ⌘]).
- **Tool rows** show a second line only when it adds something, such as a count or a result.
- **New project** has a **Create Library and Results folders** option, and opening an existing folder writes nothing to it.

### Also in this update

- **Autopilot** no longer blocks work in the chat's own folders, shows any block on the blocked step in the chat with an **Allow** button that works, and a review it can't make says why instead of "Review Failed".
- **Fewer freezes on Windows,** including during the first launch on slower laptops and with many connectors installed.
- **Projects that contain `.asar` files** can be copied, imported and deleted again.

[Read on multilo.com](https://www.multilo.com/changelog/paper-cards-retractions-library-access)

## 2.0.192–2.0.194 (2026-12-05)

**Suggested connectors, cheaper chats, cooler PCs**

### The connector a task needs, one click away

When a task needs a tool you haven't connected, such as your calendar or a research database, the agent now finds the right connector and offers it in the chat with a **Connect** button. Connectors that fail to start are no longer retried on every use.

### Long chats cost far less

- **Claude Sonnet, Opus and Fable now start with a 200K context window,** so long chats are summarised sooner instead of growing to almost a million tokens. If you need the full window, turn on **1M context** under Advanced in the model menu; it uses more credits in long chats.
- **Coming back after a break** no longer re-sends the whole conversation: the summary prepared earlier is used instead.
- **Prompt suggestions** never re-send a whole chat just to suggest your next message.

### Cooler laptops and a faster app

- **Library indexing is gentler:** helpers run at background priority, a big indexing pass waits for mains power on battery, and **Settings → Library** shows what indexing is doing and why it is waiting.
- **Launches are faster:** compiled code is kept between launches, and libraries only one action needs load when that action runs.
- **Saved chats open quickly,** even with hundreds of them, and long chats open at their latest message.
- **Word documents open faster,** and showing a PDF to the agent no longer freezes the window.
- **Fewer Windows freezes** when starting programs, watching project files or installing an update.

### Easier to follow a chat

- **A "New" line** marks the first message that arrived while you were away, and the ↓ button shows how many are new.
- **Message times** ("2 hours ago") appear at the end of each message's action row.

### Also in this update

- **Fewer built-in skills to choose from:** the agent sees 15 core skills instead of 33, with specialist skills available when you turn them on. The Office skills are now named `docx`, `xlsx` and `pptx`, so they aren't confused with Google Docs, Sheets or Slides.
- **Steps only you can do,** such as signing in to your own account, are explained once with exact steps instead of being tried again and again.
- **Autopilot** no longer blocks Multilo's own built-in skill scripts.
- **A background subagent finishing** no longer shows up as if you had typed a message.

[Read on multilo.com](https://www.multilo.com/changelog/suggested-connectors-cooler-laptops)

## 2.0.191 (2026-12-03)

**Real Word pages, Excel grids, longer documents**

### Word files as real pages

The Word preview now lays a document out as pages, with page breaks, page numbers and footnotes in the right places, tables that split across pages, and multi-column layouts. Charts, SmartArt diagrams, shapes and text boxes now show too, instead of being left out.

### Spreadsheets as real grids

Excel files (and `.ods`) preview as a proper grid with the sheet's own column widths, cell colours, borders, number formats, conditional formatting, tables, notes, charts and sparklines. Very large sheets stay fast: a million cells open in about a second.

### Long documents at the length you ask for

- **Literature reviews, theses, reports and proposals** are now written section by section into a file, to the length you ask for, such as "20 pages with 60 references" or "2,500 words", instead of a few pages in one chat reply.
- **Papers with no free copy are kept** and listed, rather than quietly dropped.
- **The paper table is back:** a literature search again gives you a table of the papers it found.

### Figures for journals

When you ask for a journal figure, Multilo previews TIFF and EPS files so it can check them, follows a recipe for multi-panel figures, and takes a second look to confirm the size and resolution before it reports back.

### Smoother and lighter

- **Typing and selecting in long documents** is smoother, and opening a folder in a large project no longer redraws the whole file tree.
- **Streaming replies** use far less work, so long answers don't slow the window.
- **Windows starts faster:** launches no longer stall for several seconds on slower laptops, and a cause of constant background CPU use is fixed.

### Your credits go further

- **Background work no longer counts against your message limits,** and small helper jobs run on smaller, cheaper models.
- **At your plan's limit,** background work pauses and picks up again when credits are back, while your own chat messages are never held back.
- **Repeated messages reuse the conversation's cache more reliably,** so long chats cost less.

### Also in this update

- **A command that needs folder trust** now shows Multilo's own trust prompt, even when the agent is working in the background.

[Read on multilo.com](https://www.multilo.com/changelog/word-pages-excel-grids-long-documents)

## 2.0.190 (2026-12-02)

**Link files with @, and a lighter, faster app**

### Link to anything in your project with @

In a document, type `@` and the menu now offers more than sources:

- **Sources** first, so Enter still cites a paper as before, plus **Search sources…** for the full citation picker.
- **Link to file or folder:** pick any page, file or folder in your project, or **Browse files and folders** to find one.
- **New file…** creates a new file and links it, without leaving the page you're on.
- **Dates:** insert today's or tomorrow's date.

Typing `[[` opens the same list of pages, with **Link to a web address…** for a URL. Links are saved as ordinary Markdown links, so the file reads the same in any Markdown editor.

### See where a link goes before you click

Links to your project's files show as small chips. Hover over one and a card shows where it leads: the first lines of a page, a picture's thumbnail, how many items a folder holds, or a file's size. Click the card to open it. If the file has been moved or deleted, the link says so.

### Lighter and faster

- **Uses far less memory:** Multilo no longer keeps every saved chat in memory. Chats you aren't looking at load when you open them, so the app starts lighter and stays lighter with hundreds of chats.
- **No more freezes in long chats:** while a reply streams in, only the new text is redrawn, so the window stays responsive even in chats with hundreds of steps.
- **Installing an update** no longer makes memory jump or the window freeze.
- **Thousands of files changing at once** in your project, such as during a build or install, no longer freezes the app.
- **Cooler laptops:** animations pause while the window is hidden.

### Also in this update

- **A dropped connection near the end of a reply** no longer ends a long run; the work already received is kept.
- **Setting up Python** works on every message, even on a PC that didn't have it.
- **Models your location can't use** are explained in Settings and the model menu, instead of asking you to sign in.

[Read on multilo.com](https://www.multilo.com/changelog/link-pages-with-at-lighter-app)

## 2026-12-02

**Google Sheets, Slides and NotebookLM connectors**

### Spreadsheets, decks and notebooks, in the chat

Multilo now connects to **Google Sheets**, **Google Slides** and **NotebookLM**, through Google's own servers. Google has reviewed and verified Multilo's access to all three.

- **Google Sheets:** paste a link to a sheet and ask about it, or have Multilo write a results table, add rows or set formulas.
- **Google Slides:** paste a link to a deck to summarise it or bring its points into your draft, or have Multilo add and edit slides.
- **NotebookLM:** see your notebooks and their sources, create a notebook, or add a web page as a source. Google offers it as a preview for personal Google accounts.

Sheets and Slides open only the files you link to; they don't ask for access to the rest of your Google Drive. Multilo changes your files only when you ask, and shows you each change before it runs.

### Connect

In Multilo, open **Settings → Customize → Connectors → Discover**, find the connector and press **+**. Sign in with Google in your browser and allow the permissions it lists.

### Your Google data

What the assistant reads from Google goes only to the AI model you chose, for that request. Multilo doesn't store it on its servers or use it for training. Remove a connector at any time in Settings → Customize → Connectors, or revoke Multilo at myaccount.google.com/permissions. Read more in the [privacy policy](https://www.multilo.com/privacy).

[Read on multilo.com](https://www.multilo.com/changelog/google-sheets-slides-notebooklm-connectors)

## 2.0.188–2.0.189 (2026-12-01)

**Source cards, prompt suggestions, browser tools**

### Sources you can see at a glance

- **Source cards above the answer:** the first few sources show as cards with their site and icon, and one more card opens the full list, with the sources the answer cites listed first.
- **Site tags inside the answer:** each fact links to its source as a small grey tag with the site's name, right after the claim, instead of a list of links at the end.
- **Related questions** appear under research answers so you can dig deeper in one click. Close them with the ×, or turn them off in Settings → Agent.

### Your next message, suggested

After a few turns, the empty chat box shows the message you're most likely to send next in grey. Press Tab or → to use it, or just type something else. Turn it off with **Prompt suggestions** in Settings → Agent.

### Citations that don't go missing

If you press Tab before autocomplete has found its source, it now waits a moment and inserts the sentence and its citation together, instead of leaving the citation out. The paper search behind it is faster too.

### A more capable built-in browser

- **Point at part of a page:** a picked element goes into your message as one chip, and hovering over it shows what's included.
- **The agent sees more:** it can read the page's console and network replies, read just one part of a page, click or drag at a point on a screenshot, scroll, and choose options in drop-down lists.
- **Phone, tablet and dark mode:** the browser's ⋮ menu can show a page at desktop, tablet or phone size, in light or dark.
- **Links open in your default browser,** where your logins and extensions are. To use the built-in browser instead, turn on **Open links in the built-in browser** in Settings → Browser.

### A familiar layout

The chat now sits in the middle with the sidebar on the left, and the chats list is grouped by date. New users land straight on an empty chat, ready to type.

### Also in this update

- **Credits don't stop a task early:** requests carry on while you still have credits left, and running out shows one clear message.
- **Models your plan doesn't include** are never used by mistake. The chat runs on your plan's model and says so.
- **Long chats no longer get summarised too early.**
- **Fewer freezes and crashes on Windows** during long runs.
- **Python setup and PowerShell commands** work more reliably, and a failed tool says why.

[Read on multilo.com](https://www.multilo.com/changelog/source-cards-prompt-suggestions)

## 2026-12-01

**Google Calendar and Google Tasks connectors**

### Your calendar and tasks, in the chat

Multilo now connects to **Google Calendar** and **Google Tasks**, through Google's own servers. Google has reviewed and verified Multilo's access.

- **Google Calendar:** ask what's on your schedule, find a free 30 minutes across your calendars, and add, move or delete events. Accepting or declining invitations works too.
- **Google Tasks:** see your task lists, turn the next steps in your draft into tasks, and tick them off when they're done.

Multilo changes your calendar or tasks only when you ask, and shows you each change before it runs. For a delete, Google also asks you to confirm.

### Connect

In Multilo, open **Settings → Customize → Connectors → Discover**, find Google Calendar or Google Tasks and press **+**. Sign in with Google in your browser and allow the permissions it lists.

### Your Google data

What the assistant reads from Google goes only to the AI model you chose, for that request. Multilo doesn't store it on its servers or use it for training. Remove a connector at any time in Settings → Customize → Connectors, or revoke Multilo at myaccount.google.com/permissions. Read more in the [privacy policy](https://www.multilo.com/privacy).

[Read on multilo.com](https://www.multilo.com/changelog/google-calendar-tasks-connectors)

## 2.0.187 (2026-11-28)

**Review changes, refine in place, transcript views**

### Review every change the AI made

- **Above the chat box,** a list shows the files this chat changed and how many lines were added and removed, with **Keep** and **Undo** for all of them.
- **Review all changes** opens a Changes tab with each file's differences, and Keep or Undo for each file or each single change.
- **In the file itself,** a bar shows which change you're on, such as "2 of 5", with arrows to move between them and on to the next file.

### Rewrite a selection where it is

Select text and pick a Refine option, or type what you want, and the rewrite appears in a small box right beside your selection, without opening a chat. Choose **Replace**, **Insert below**, **Try again** or discard it, and nothing on your page changes until you do.

### Choose how much of the agent's work you see

Each chat has a **Transcript view**: **Normal**, **Thinking** (shows the agent's reasoning) or **Verbose** (every step and command opened). Change it from the chat's menu, or press Ctrl+O on Mac (Ctrl+Alt+O on Windows) to cycle through them. **Settings → Agent → Transcript view** sets the view new chats start in.

### Background work you can follow

- **The bar above the chat box** lists each running task or background subagent with its time, instead of just a count.
- **A background subagent that needs your approval** now asks you in the chat you're in.

### Faster updates

**Restart to Update** no longer leaves an empty screen for up to half a minute on a Mac, and doesn't wait longer than it needs to on Windows.

### Also in this update

- **Word, PDF, Excel and figure files** made by a script now appear as file cards in the chat.
- **"Format only"** requests keep your words, title, headings and pictures exactly as they were.
- **Asking for the Word file again** now gives you the latest revised version.
- **Web access set to Ask** now asks the first time a chat needs the web, and **Turn on web access** carries the turn on.
- **Try again** stays on a failed turn, even after a background task finishes, and a plan limit shows how to continue instead.
- **Fewer freezes on Windows,** and the terminal tools understand PowerShell and Command Prompt.

[Read on multilo.com](https://www.multilo.com/changelog/review-changes-refine-in-place)

## 2.0.184–2.0.186 (2026-11-27)

**See model costs, zoom the window, and more**

### Know what a model costs before you pick it

Each model in the model menu now says whether it's **Low cost**, **Medium cost**, **High cost** or **Very high cost**, and hovering over it shows how many credits it uses per million tokens. A long session on a top model can use a lot of credits, so you can now see that before you choose.

### Every chat keeps its own model

A chat remembers the model and level it runs on. Switching chats shows that chat's own choice, and a new pick sets the default for new chats without changing the others. If a chat's model is retired, Multilo tells you once and moves the chat to Auto.

### Zoom the whole window

Cmd/Ctrl + `=` and Cmd/Ctrl + `−` now zoom the whole window, and Cmd/Ctrl + `0` resets it. Multilo remembers your zoom.

### A cleaner window

- **Tabs** are simpler rounded pills with grey file icons, and the close button shows on hover.
- **The chat's top row** moves up into the title bar when there's room.
- **Chats list:** **Collapse All** and **Expand All**, like the Files pane.
- **The document outline** and the **References** block open by default.

### Also in this update

- [**/loop**](https://www.multilo.com/changelog/loop-repeat-a-prompt) repeats a prompt in a chat on an interval or whenever the agent decides to check again.
- **Autopilot's safety review** now sees what you asked for when it judges an action.

[Read on multilo.com](https://www.multilo.com/changelog/model-costs-window-zoom)

## 2026-11-27

**Repeat a prompt with /loop**

Available from Multilo 2.0.186.

### Keep checking until it's done

Type `/loop` in the chat box, followed by an optional interval and a prompt. The prompt runs straight away, then again and again in the same chat. `/proactive` does the same.

- **On a fixed interval:** `/loop 15m check the build log and tell me if any step failed` runs every 15 minutes. You can also put the interval at the end, as in "every 2 hours".
- **When the agent decides:** leave out the interval, and after each run the agent picks when to look again, from 1 to 60 minutes later. When the next check depends on an event, such as a command finishing or a line in a log, the event wakes the loop at once.
- **With no prompt:** `/loop` on its own runs your `.multilo/loop.md` file, or a built-in check that carries on with unfinished work in the chat.

When the task is done, the agent stops the loop itself.

### A quiet chat while it waits

- The strip above the message box shows "/loop waiting · next check at …" and why the agent chose that time.
- Checks that find nothing new fold into one line that counts them, instead of filling the chat.
- To stop a loop that's waiting, press **Esc** in the empty message box, or ask the agent to stop it.

### Loops of an hour or more

For an interval of an hour or more, or words like "every morning", the agent asks whether to set it up as a **Scheduled task** instead. A scheduled task keeps running with no end date and starts each run in a new chat. A loop in a chat runs while Multilo is open, for up to 30 days.

### Also new

- **Scheduled tasks in a chat** now last 30 days instead of 7, and come back with their chat when you reopen Multilo, skipping the runs they missed.
- **Hooks:** UserPromptSubmit hooks also run for loop checks and scheduled prompts, and get a `source` field that says where the prompt came from.

[Read on multilo.com](https://www.multilo.com/changelog/loop-repeat-a-prompt)

## 2.0.183 (2026-11-25)

**Insert blocks with /, and manage your account**

### Press / to insert a block

In a document, type `/` to open a menu of blocks, and keep typing to search it:

- **Basic blocks:** text, headings, bulleted, numbered and to-do lists, quotes, code, dividers and tables.
- **Advanced blocks:** callouts, two or three columns, standalone and inline equations, and a bibliography of the works you cite. Callouts and columns are saved in standard Pandoc and Quarto Markdown.
- **Media:** images, links to a web page or a file in your project, and today's date.
- **AI:** **Continue writing** suggests the next sentence with a citation, **Citation** finds a source for the sentence you're on, and **Ask AI** edits, summarises or answers questions about the document.

An empty line shows "Press / to insert blocks" so you know it's there.

### Your account in Settings

- **Account:** change your name, see **Where you're signed in** on every device and sign any of them out, **Log out of all devices**, or delete your account.
- **Buy credits:** pick an amount and pay with a saved card without leaving Multilo. Bought credits last 12 months.
- **Extra usage:** keep working after your plan's credits run out, with a monthly limit you set.
- **Signing in by email** asks for the 6-digit code from the email, or you can click the link in it.

### A clearer task list

Background tasks in a chat are grouped into **Running** and **Finished**, with **Clear finished** to tidy up. Deep Research's researchers now keep working after your turn ends, report back when they're done, and show in the list.

### Also in this update

- **Office previews are simpler:** the Word preview's **Edit as Markdown** button and the slide viewer's **Edit as Slides** button are gone, because the copies they made didn't keep all of the original's formatting. Use **Open with default app** to edit the original, or ask the agent to change it.
- **The Slides pack** no longer has an Import from PowerPoint command, for the same reason.

[Read on multilo.com](https://www.multilo.com/changelog/slash-blocks-account-settings)

## 2.0.182 (2026-11-24)

**Better question cards, and Multilo at sign-in**

### Question cards, rebuilt

When the agent stops to ask you something, the question card has been rebuilt:

- **The recommended answer is already picked,** and **Next** or **Submit** is always there. Press Cmd/Ctrl+Enter from anywhere in the card to send it.
- **Tabs** at the top show each question as answered, skipped or open, and **Review your answers** shows everything before you send it.
- **Previews:** an option can show what it would look like before you choose it.
- **Add note** lets you explain your pick.
- **Chat about this** talks it through before you choose, and sending a normal chat message skips the open questions.
- **Esc** skips the rest, and the card can be folded to one line.

### See which chats need you

Each chat in the list has a chat icon, turns bold when a background run finishes, and says **Waiting for you** when it has a question for you. The notification bell is gone; status messages float at the bottom of the window, and **Update** sits in the title bar.

### Multilo at sign-in, and in the background

In **Settings → General → Startup and background**:

- **Open Multilo when you sign in**, so updates are ready before you need them.
- **Keep running when the window is closed:** Multilo stays in the notification area (or the Dock on Mac), so updates and agents carry on.

### Also in this update

- [**Sidebar on either side**](https://www.multilo.com/changelog/sidebar-left-or-right): put the sidebar on the left or the right of the window.
- **Your mode is remembered:** the mode you pick, such as Autopilot, is what new chats start in. Open chats keep their own.
- **Office files open as read-only previews:** Excel sheets show their formatted values, Word documents can be opened as Markdown with **Edit as Markdown**, and **Open with default app** opens the file in Office.

[Read on multilo.com](https://www.multilo.com/changelog/question-cards-open-at-login)

## 2026-11-24

**Put the sidebar on the left or the right**

Available from Multilo 2.0.182.

### Sidebar on either side

The sidebar (Files, Agents, Scheduled, More and your chats) can now sit on the left or the right of the window. The chat always takes the other side, and your open files stay in the middle.

- **Settings:** open **Settings › General › Appearance** and choose **Sidebar position: Left** or **Right**.
- **Right-click the sidebar** and choose **Move sidebar right** (or **left**). **Hide sidebar** is there too.
- **View menu:** **View › Move Sidebar Right** (or **Left**).
- **Command palette:** run **Toggle Sidebar Position**.

New installs start with the sidebar on the left. If you already use Multilo, nothing moves until you change it.

### Also new

- **Everything follows the side you pick:** the back and forward arrows and the sidebar button sit above the sidebar, the close arrows on its panes point toward it, and its menus open on the inside.
- **Clearer screen-reader labels:** the sidebar's sections and close buttons no longer name a fixed side.

[Read on multilo.com](https://www.multilo.com/changelog/sidebar-left-or-right)

## 2.0.180–2.0.181 (2026-11-22)

**Research talk slides and updates that resume**

### Slides for research talks

Ask Multilo for a presentation and it now builds the kind of deck a research talk needs:

- **Evidence slides:** one figure or result per slide, with the takeaway as the title and up to two callouts drawn on it.
- **Native charts** in PowerPoint (column, bar, line and pie) with readable colours and data labels, plus slides for a key number, a diagram, an equation with its terms explained, or a comparison.
- **Builds:** items can appear one click at a time, as PowerPoint animations or as one page per step for a PDF.
- **Venue profiles and templates:** decks can follow a conference's format, or start from your own PowerPoint template.
- **Talk checks:** every number on a slide is traced back to its source, and alt text is added to charts and pictures.

### Long chats keep going

- **No more "Too many messages":** a long chat is summarised and carries on instead of stopping over its size.
- **Cheaper long chats on Claude models:** the conversation's cache now lasts an hour on Multilo's included credits, so coming back after a break doesn't cost as much.

### Updates that resume

An update download that's interrupted now picks up where it stopped, instead of starting again from the beginning.

### Also in this update

- **The AI's edits to an open document** change only the parts it rewrote, so your cursor, review marks and undo history stay as they were.
- **Steadier when memory runs low:** when library search restarts, it keeps running apart from the rest of the app.
- **Security hardening:** stronger checks on update files, extension packs, downloaded tools, web addresses and local pages the agent opens.

[Read on multilo.com](https://www.multilo.com/changelog/research-talk-slides-resumable-updates)

## 2.0.179 (2026-11-19)

**Smoother updates and a steadier start**

### Installing a new version while Multilo is open

- **On Mac:** opening a newer Multilo while an older one is running used to do nothing visible. Now you see "Multilo is already open" with **Quit Multilo** or **Keep Using** the open version, so you can switch to the new one in a click.
- **On Windows:** the installer asks before closing an open Multilo and closes it normally, instead of force-closing it, and it no longer stops other programs' tools running on your PC.

### Steadier on every computer

- **No freeze shortly after launch on some Macs:** reading the system's security certificates no longer blocks the app.
- **A crash on Windows PCs with some file-sync tools is fixed:** Multilo deletes its own temporary files directly instead of sending them to the Recycle Bin.
- **Crash and freeze reports carry more detail**, so problems can be found and fixed faster.

[Read on multilo.com](https://www.multilo.com/changelog/smoother-updates-steadier-start)

## 2026-11-19

**GPT-6.2 Astra, GPT-6.2 Sol and Gemini 4 Hydrogen**

Three new models are now available in Multilo. Pick one from the model menu under the chat box.

### GPT-6.2 Astra

OpenAI's newest top model, with levels from **Low** to **Max** (Medium by default). It replaces GPT-6 Astra in the model menu. Included with **Pro+**, Business and Enterprise.

### GPT-6.2 Sol

OpenAI's newest everyday model. It replaces GPT-6.1 Sol in the model menu. Included with **Pro**, Pro+, Business and Enterprise.

### Gemini 4 Hydrogen

A new Gemini 4 model for everyday work, with levels from **Low** to **Extra high** (High by default). Included with **Pro**, Pro+, Business and Enterprise.

The model menu shows what each model costs before you pick it.

[Read on multilo.com](https://www.multilo.com/changelog/new-models-gpt-6-2-hydrogen)

## 2.0.178 (2026-11-18)

**Try autocomplete, and see browser pages in chat**

### Try autocomplete in one click

- **Cite as you write** is now the first starting point under a new chat's box, and **Try it** on the Learn step opens a practice page with a half-written paragraph and a ready-made suggestion with a real citation. Press Tab to accept it. Nothing is saved to your project, and closing the page asks nothing.
- **Every empty page shows how it works:** "Start writing. Multilo suggests the next sentence, with a citation. Press Tab to accept." The hint disappears as soon as you type.
- **Your first few suggestions** show "Esc to dismiss · keep typing to skip" under them.
- **The suggestion's buttons stay on the page:** they slide left instead of running off the right edge.
- **Spell check skips citations,** so an author's name in "(Diekelmann & Born, 2010)" is no longer underlined.

### Browser pages and screenshots in the chat

When the agent opens a page in the in-app browser, the chat now shows it as a page card with a preview of the top of the page. **Open** brings that page back, and the ⋯ menu has **Open in default browser** and Copy link. The screenshots the agent takes show as small pictures you can click to enlarge.

### Also in this update

- **New projects start cleaner:** the Sample Project keeps Getting Started and no longer adds a sample essay.

[Read on multilo.com](https://www.multilo.com/changelog/try-autocomplete-browser-pages-in-chat)

## 2.0.177 (2026-11-17)

**Faster autocomplete, equations, browser settings**

### Autocomplete that keeps up with you

- **Much faster:** suggestions now stream in as they're written, and no longer wait for the paper search to finish first.
- **Only where it helps:** grey text appears at the end of a paragraph, never mid-sentence, in headings, code, tables, quotes or the References section.
- **Better-matched citations:** a paper is offered only when it fits your paragraph and document, and a web paper needs its authors, year and abstract before it can be cited.
- **Filter the papers it cites:** choose how recent (all, the last 5 or 10 years, or your own range with **Custom**), a minimum impact factor or citation count, whether to include preprints, and switch web or library search on and off.
- **Refine a suggestion** with **Shorter**, **Longer**, **More formal**, **Simpler** or **More cautious**, and rate it with 👍 or 👎.
- **See why it was cited:** a web citation shows the sentence from the abstract that backs it, and **View paper** opens the free full text beside your document at that passage.

### Equations

Type `$…$` for an equation inside a sentence, or `$$…$$` for one on its own line, and it renders as you write. Click an equation to edit it with a live preview. Equations export to Word as real, editable Word equations and to LaTeX as TeX, while prices such as "$5 and $10" stay plain text.

### A Browser page in Settings

**Settings → Browser** brings the agent's web settings together:

- **Websites the agent can use:** see and change the sites you've allowed or blocked, and set the **Default for new sites**: Ask, Always allow or Block.
- **Built-in browser:** **Open links in the built-in browser**.

### Also in this update

- **Large Excel files no longer freeze the app** while they open or save.
- **On a PC without git,** Multilo checks once instead of trying again and again.
- **Small fixes:** the chat's scroll-down arrow no longer covers the model picker, repeated tool lines are gone, and tooltips no longer repeat a button's label.

[Read on multilo.com](https://www.multilo.com/changelog/faster-autocomplete-equations)

## 2.0.176 (2026-11-16)

**Undo or keep each AI change, and lighter tabs**

### Undo or keep each AI change

When the AI changes a Markdown page, each change now has two clear buttons, **Undo** and **Keep**, in the page and in the Edit panel, and a bar at the top of the page offers **Undo all** and **Keep all**. Both choices are equally easy to see.

### Import whole folders

The **Import** button now brings in a whole folder, subfolders included, as well as files. Nothing is overwritten: a name that's taken comes in as a copy. [Read more about importing folders](https://www.multilo.com/changelog/import-folders).

### Browser tabs that give memory back

When your computer runs short of memory, pages in the in-app browser that you aren't looking at let go of it. The tab stays, and the page comes back with its history when you open it again.

### Also in this update

- **Rounded hover help:** tooltips are now small rounded boxes that wrap to short lines, and the worktree switch is just an icon.
- **Library search starts on Intel Macs again:** the library index had stopped starting on some Intel Macs and now runs as it should.
- **Freezes and crashes are reported more clearly**, so they can be found and fixed faster.

[Read on multilo.com](https://www.multilo.com/changelog/undo-keep-ai-changes-lighter-browser)

## 2.0.175 (2026-11-16)

**Worktree chats, scheduled tasks, your shortcuts**

### A chat in its own git worktree

Two agents working in the same folder can overwrite each other. Now a chat can work in its own git worktree instead.

- **Turn it on for a new chat** with the worktree switch beside the project chip (shown in a trusted git project). The chat gets its own branch and folder, and gitignored files listed in `.worktreeinclude`, such as `.env`, are copied in.
- **See what it did:** a bar above the chat box shows the branch and how many changes and commits it has, with **Open folder** and **Move to project**, which brings all of its work into your project as uncommitted changes.
- **Move an existing chat** with **Move to worktree** in the chat's menu.
- **Choose the starting point** in Settings with **Start worktrees from**: the current commit or the default branch.
- **Archiving** removes a clean worktree, and asks first if it still holds work.

Every chat also now works in its own project, even while you look at another chat or document.

### Scheduled tasks

A new **Scheduled** page on the right bar keeps tasks that run on their own, each as a new chat in its project:

- **On a schedule**, such as every Monday morning. A run missed while Multilo was closed runs once when it starts.
- **From a URL:** each task can have its own address and token, so another tool can start it.
- **From GitHub:** when a pull request or issue opens, or a release is published, in a repository you choose.

Each run lands in the page's runs list, and you can also ask in a chat: "every Monday, check for new papers on X". **Run now** starts a task at once.

### Change any keyboard shortcut

**Settings → Keyboard Shortcuts** (⌘K ⌘S / Ctrl+K Ctrl+S) lists every command and its key. Search it, click **Record Keys** to change one, or edit `keybindings.json` directly. Menus show your keys.

### Accessibility settings

A new **Accessibility** page in Settings:

- **Screen reader mode** turns on the code editor's screen-reader support and adds headings to each chat turn.
- **Reduce motion** follows your system, or stops all animation.
- **High contrast** follows Windows High Contrast and macOS Increase Contrast.

### A simpler model menu

The model menu is now a short list: Auto, then the newest model of each family, with **More models** for the rest. The effort level shows beside the model's name.

### Also in this update

- **Privacy settings** are now two switches, usage data and crash reports, and error messages are never sent.
- **Explore in a Fable chat** runs its searches on Opus.

[Read on multilo.com](https://www.multilo.com/changelog/worktree-chats-scheduled-tasks)

## 2026-11-15

**Import whole folders into a project**

Available from Multilo 2.0.176.

### One Import button for files and folders

- **Import → Folder...** copies a whole folder into your project, with everything inside it, subfolders included. **Import → Files...** works as before.
- **The same menu everywhere:** the Import button on the explorer toolbar, the **Import** tile on a project with no files yet, and the right-click menus on a folder or on empty space.
- **You pick where it goes:** it lands in the selected folder, or at the top of the project, and the picker's title names the destination.
- **Nothing is overwritten:** if the name is taken, the copy comes in as `Field Notes (1)` or `results (1).csv`.
- **Copies only:** an imported folder is a copy inside your project; Multilo doesn't keep watching or reading the original.

Dragging a folder from your computer onto a project still asks whether to **Copy Folder** or **Add Folder to Workspace**.

[Read how importing works](https://docs.multilo.com/writing/export-and-import#add-files-and-folders-to-a-project)

[Read on multilo.com](https://www.multilo.com/changelog/import-folders)

## 2.0.174 (2026-11-14)

**Send while a chat works, and a browser per chat**

### Send while a chat is working

You no longer have to wait for a run to finish, or stop it, to say something.

- **Enter steers:** while the agent works, the button turns back into **Send** as soon as you type, and your message joins the run at the agent's next step.
- **Tab queues** the message for when the run ends.
- **Cmd/Ctrl+Enter** stops the run and sends your message straight after.
- **Stop keeps your queue:** anything you queued goes next. Remove a queued message with the ✕ on its chip.
- **Your choice of default:** in **Settings → AI Agent → Messages sent while the agent works**, pick **Steer** or **Queue** for what Enter does.

### A browser that keeps each chat's pages

- **Pages stay with their chat.** The pages a chat opens show while that chat is on screen. Switch chats or projects and they are put away, not closed, so a running chat keeps working in them and they come back when you return.
- **Your own tabs come back** with their project, and after a restart.
- **Chats only use their own pages.** An agent can't read or click your tabs, or another chat's pages, until you turn on **Share with Multilo** after the address bar. Agents can also close the pages they opened, and deleting a chat closes its pages.
- **Local files open in the browser.** Type a file path in the address bar, or right-click an `.html` file in the explorer and choose **Open in Browser**.
- **Cmd/Ctrl+Shift+B** shows and hides the browser (**View → Toggle Browser**), and app shortcuts such as Cmd/Ctrl+P, Cmd/Ctrl+Shift+F and Cmd/Ctrl+` now work while a web page has focus.

### Start a chat from a link

A `multilo://open?q=…` link opens a new chat with the prompt in its box, and `cwd=` can name the folder. Nothing is sent until you press Enter, and a line under the box says the prompt came from an external link. Course pages and supervisors can now share "start this task" in one click. `multilo://settings/privacy` and other settings links open Settings at that page.

### For organisations

Multilo can export usage metrics and events over OpenTelemetry to your own monitoring, using the standard OpenTelemetry settings. It is off unless an administrator turns it on, and prompts are left out unless they choose to include them.

### Also in this update

- **Auto explains itself:** the model picker now says Auto picks one model for each chat and keeps it.
- **Line counts match:** a file card's +/− counts now agree with the "files changed" bar.
- **Going back to a project** shows its last chat again, not a blank new one.

[Read on multilo.com](https://www.multilo.com/changelog/send-while-working-browser-per-chat)

## 2026-11-12

**Windows on Arm, new research connectors and more**

### A native build for Windows on Arm

Multilo now has its own Windows ARM64 installer. On the download page, the Windows card has a second button, **Download for Windows ARM64**, with its own checksum, and Arm PCs get Arm updates from then on.

### 19 new connectors

Connect Multilo to research and teaching tools from **Connectors**:

- **Research and health:** PubMed, ClinicalTrials.gov, bioRxiv and medRxiv, ChEMBL, Open Targets, SNOMED CT, ICD-10 Codes, CMS Coverage, Synapse, Addgene and AdisInsight.
- **Teaching and learning:** Oak National Academy, DataCamp, Brisk Teaching, Menti and Diffit.
- **Notes and computation:** Evernote, Roam Research and Wolfram.

Each one is listed in the [connector marketplace](https://www.multilo.com/marketplace/connectors).

### Menus and dialogs in your language

The application menu, the Dock menu and Windows jump list, right-click menus and the app's own dialogs now follow the language you chose for Multilo, in all 13 languages. They switch at once when you change it.

### Works on more networks and setups

- **Proxy sign-in:** a proxy that asks for a username and password now gets a sign-in box, and **Remember my credentials** keeps them in your system keychain.
- **Help → Collect Diagnostics…** saves one .zip of logs and system details to send to support. Nothing is uploaded, and it never includes your chats, projects, settings or keys. **Help → Open Logs Folder** is there too.
- **Screen readers:** the code editor turns on its screen-reader mode by itself when VoiceOver, NVDA, JAWS or Narrator is running.
- **For organisations:** administrators can allow or block extension packs and provide shared instructions and skills from a managed folder.

### Faster and steadier

- **Saving a chat is about three times faster**, because a save no longer re-reads every other chat.
- **Word documents open faster:** a long document is laid out once, not once per paragraph.
- **A chat with thousands of steps keeps saving.**
- **An agent never damages a file saved in an older text encoding**: it refuses to edit it instead.
- **A reply that drops mid-stream is sent again**, up to three times.
- **Your API keys** in Settings lists your saved keys again.
- **Retry, Try again and Resend** show an error when they can't send, instead of failing silently.
- **Quitting waits for the chat it is already saving**, so a slow PC no longer loses the last message.

[Read on multilo.com](https://www.multilo.com/changelog/windows-arm-research-connectors)

## 2026-11-11

**Run commands with !, add files with @**

### `!` runs a command from the chat box

Start a message with `!` and the rest runs as a shell command in the chat's project. The command and its output go into the chat, and the AI answers with them in view. Your deny rules and folder trust still apply, and ↑ brings the command back.

### `@` adds any file or folder

Type `@` and pick from your project's files and folders, newest first. A pick adds the file or folder to the chat as a chip you can see and remove, just like dragging it in from the explorer. In a workspace with several folders, each row names its folder.

### Terminal output in the chat

Right-click a terminal and choose **Add Selection to Chat** or **Add Last Command to Chat**, or type `@` and pick an open terminal. The text is attached as data for the AI to read, never as instructions to follow.

### Instructions your project already has

- **AGENTS.md is always read**, next to CLAUDE.md and CLAUDE.local.md, in every folder.
- **Compact instructions:** add a "Compact instructions" section to your project's instruction file and every summary of a long chat follows it.

### Autopilot gets a safety review

In Autopilot, commands, web requests and connector actions are now checked by a model before they run. Downloading and running scripts, sending data elsewhere, exposing credentials, destructive git commands and anything you said not to do are blocked; the agent is told why and keeps working, and a notice lets you allow that one action. Chained commands such as `npm test && git status` no longer ask when every part is already allowed.

### Undo reaches every change

- **Rewind and review cover every file a chat changed**, in any folder of the workspace and outside it. An agent's delete outside a project goes to the system trash.
- **Your project stays clean:** old versions and deleted files are kept in Multilo's own data, not in the project, so Dropbox and OneDrive no longer sync them to co-authors. Versions saved before still restore.
- **Rewind points are kept per chat**, so one busy chat no longer pushes out another's.

[Read on multilo.com](https://www.multilo.com/changelog/shell-commands-files-in-chat)

## 2026-11-11

**Fable 5.2, GPT-6.1 Terra and Gemini 4 Carbon**

Three new models are now available in Multilo. Pick one from the model menu under the chat box.

### Claude Fable 5.2

Anthropic's newest Fable model. It replaces Claude Fable 5.1 in the model menu. Included with **Pro+**, Business and Enterprise.

### GPT-6.1 Terra

A lower-cost OpenAI model for everyday work, with levels from **None** to **Max** (Medium by default). Included with **Pro**, Pro+, Business and Enterprise.

### Gemini 4 Carbon

Google's Gemini 4 model, alongside Gemini 4 Argon. Included with **Pro+**, Business and Enterprise.

The model menu shows what each model costs before you pick it.

[Read on multilo.com](https://www.multilo.com/changelog/new-models-fable-5-2-terra-carbon)

## 2026-11-09

**APA Word documents and web access you approve**

### APA 7 Word documents, straight from Markdown

Ask for a paper in APA style and Multilo now writes the Word document that way from the start: APA heading styles, double spacing, left alignment and bold table labels.

- **Page breaks, hanging indents and APA tables** come from the Markdown itself, so the layout is right without slow workarounds inside the Word file.
- **Word tables keep Word's own cell margins**, and long tables stay readable.
- **The Word view fits the width of the text**, so a page stays readable in a narrow window.
- **Numbers in write-ups follow APA style.**

### References checked properly

Each reference is now checked field by field against its record (authors, year, volume, issue and pages) and the kind of source is named. Open-access papers are recognised from their licence and from PubMed Central. If a claim check could not run, Multilo says so instead of staying quiet, and any step that failed is reported.

### Web access you approve

The Web switch in the chat box is gone. When a chat needs the internet, Multilo asks on the spot, and your answer holds for that chat. In **Settings → Web access** you choose the default: **Ask** the first time a chat needs the internet, or **Always allow**. While the web is on, the Sources button shows **· Web**, and its library count follows the files saved on disk.

### Spreadsheets in their own format

`.xls` and `.ods` files open in the spreadsheet viewer and save back in their own format.

### Also in this update

- **Closing a window is instant.** The window leaves the screen at once and the chat finishes saving out of sight.
- **An expired sign-in is renewed** and the request sent again, so a long chat does not fail halfway.
- **A chat open in two windows** no longer shows "Chat changes are not saved to disk".
- **Autosave never brings back a file** you deleted on disk.
- **Go to Line works from anywhere**, zoom in always zooms, and the context meter is a small pie.

[Read on multilo.com](https://www.multilo.com/changelog/apa-word-documents-web-access)

## 2026-11-08

**Data analysis skills, reviews and memory import**

### Work with your data

Five new built-in skills turn a data file into results you can report. You don't need to call them by name; ask in your own words and the right one loads.

- **analyze** answers questions from a CSV, TSV or JSON file: "what does my data show?"
- **explore-data** profiles and cleans a dataset, including SPSS, Stata and R files, and saves a cleaned copy beside the original.
- **statistical-analysis** picks the right test, checks its assumptions, runs it, and reports the effect size with its confidence interval.
- **create-viz** makes the right chart for your question, ready for a paper.
- **validate-data** checks a draft against its data before you submit: every number, table and chart recomputed, and every mismatch listed.

### Systematic reviews

The new **systematic-review** skill helps with a systematic or scoping review: a protocol, repeatable searches, screening, a PRISMA diagram, data extraction, risk of bias and meta-analysis.

### Make your own skills

Ask Multilo to "turn what we just did into a skill" and the **skill-creator** skill writes it, tests it and improves it. Type `/init` and Multilo looks around your project and writes an `AGENTS.md` describing it, so every chat starts knowing how the project works.

### Bring your memory from another assistant

In **Settings → Memory**, click **Import from another assistant**. Multilo gives you a prompt to run in ChatGPT, Claude or Gemini, reads what you paste back, shows you what it plans to remember, and saves it only when you say yes. Sensitive details like health or money are left out, and instructions hidden in the paste are never followed.

### Auto uses fewer credits

When the model is set to **Auto**, Multilo now uses the efficient model unless your task needs a stronger one, and keeps one model for the whole chat. Long chats also reuse more of what was already sent, so the same work costs less.

### See what fills the chat

`/context`, or the ring beside the chat box, now shows a coloured bar of what the chat is holding (instructions, tools, skills, subagents, messages) and how much room is left before it compacts, with tips when something is taking too much. It works in every chat, and after a restart.

### Also in this update

- **Full author names:** literature search results show authors' full names.
- **Multilo now needs macOS 13 (Ventura) or later**, as it moves to a newer, supported version of Electron.

[Read on multilo.com](https://www.multilo.com/changelog/data-skills-memory-import)

## 2026-11-04

**A fresh new chat, a fuller browser, workspaces**

### A new chat that helps you start

An empty chat now puts the chat box in the middle, with the project just above it and a row of starting points below: **Plan new idea** and a few common tasks, with **More** for the rest. Pick one and it fills in a prompt with blanks for you to complete. Nothing is sent until you press Enter. A few **Learn Multilo** steps sit underneath while you're getting started.

### The built-in browser, grown up

- **Type anything in the address bar.** An address goes there; anything else is searched. Choose Google, Bing, DuckDuckGo or Yahoo in the browser's ⋮ menu.
- **History, favorites and suggestions** appear as you type. **Add to Favorites** keeps a page; history is in the ⋮ menu too.
- **Find in page** (Ctrl/⌘+F), **zoom**, a right-click menu, and **developer tools**.
- **Sign-in popups work**, so "Sign in with Google" and similar buttons open and close as they should.
- **Site permissions:** a site that wants your camera, microphone or location asks first, and ⋮ → **Site Permissions** shows what each site may use. A site with a broken certificate shows a clear warning.
- **Add to Chat** sends the agent a page element, the console, or a screenshot of the page or part of it.
- **Clear browsing data** is in the ⋮ menu.

### Links from the chat

Links in chat answers now open any web page. The first time, Multilo asks whether to open them in the built-in browser or your default browser, and remembers. Change it later with **Open links in built-in browser** in the browser's ⋮ menu. Right-click a link to copy it.

### Several folders, one workspace

Add a second folder to your project and the two now form one workspace instead of looking like two open projects. Save it with **Save Workspace As…** to open the same set again, and search your libraries across every folder at once.

### Also in this update

- **Opening a chat from another project switches to that project**, so its files are there.
- **Chats are never archived just because you have many.** Older ones rest on disk and stay in your list.
- **Rewind covers every file the agent changes**, including images and other non-text files.

[Read on multilo.com](https://www.multilo.com/changelog/new-chat-browser-workspaces)

## 2026-10-28

**Jupyter notebooks, split editor, sturdier runs**

### Jupyter notebooks

Open an `.ipynb` file and it shows as cells.

- Run cells on a Jupyter kernel. Choose one with **Select Kernel**: your project's Python environment, Multilo's own Python, or your system Python. Multilo offers to install what's missing.
- Interactive charts from plotly, bokeh and vega work, and so do ipywidgets.
- Edit, add, move and delete cells. **Open as Text** shows the raw file. A notebook you didn't change saves exactly as it was.
- Later updates added a **Variables** view and **Existing Jupyter Server…** for connecting to a server you already run.

### Split the editor

Show two files side by side, or the same file twice. Use **Split Editor Right**, **Open to the Side** from a file's menu, or drag a tab to the edge of the editor. Each group has its own tabs and can show any kind of file: a PDF beside your draft, or a notebook beside its data.

### Big files and odd files

- Text files up to 1 GB open and save.
- Files that aren't text show a short notice instead of a page of symbols, with **Open Anyway** if you want to look.
- A Word file now opens straight in its preview. **Edit as Markdown** in the toolbar makes an editable copy.

### Runs that keep going

If the window reloads or crashes while the agent is working, the run keeps going in the background. When the window comes back, the chat picks up where it is, and a command that was running finishes.

### Answers that look right

Chat answers now show headings, lists, quotes, tables, footnotes, coloured code and typeset maths properly, and images appear inline. **Copy** keeps the formatting when you paste into Word or Google Docs, formulas come across as LaTeX, and each table has its own Copy.

### Also in this update

- **Rename in place:** in the file explorer, the name turns into a text box. Press **Ctrl+Alt+F** (⌥⌘F on a Mac) to find a file in the tree.
- **First-time setup is clear:** when the agent sets up Python the first time, the chat says so, shows each step and how much is left, and notes that it only happens once.

[Read on multilo.com](https://www.multilo.com/changelog/notebooks-split-editor-sturdy-runs)

## 2026-10-26

**Libraries of any size, and fewer questions**

Your library can now be as big as your research, and Multilo asks you fewer things before you get going.

### No more 200-paper limit

- Libraries of 10,000 papers and more are indexed and searched.
- Each PDF is indexed up to 100 pages and 500,000 characters by default, and PDFs up to 500 MB are read. Change the limits in Settings → Library → PDF indexing limits.
- Indexing runs in the background at low priority, so the window stays responsive while a big library is read.

### Cloud files stay in the cloud

Files that live only in OneDrive or iCloud (not downloaded to your computer) are never downloaded by background work like indexing or search. Search tells you how many cloud-only files it skipped. Once you download a file, it is indexed like any other.

### Fewer questions at the start

- No usage-data question and no "Agree & Continue" screen at first launch. The sign-in screen links to the Terms and Privacy Policy, and you can change your choices any time in Settings → Privacy.
- Opening a folder asks nothing. Multilo asks whether to trust a folder only the first time something needs to run code there, like an agent command or the terminal.

### Git Bash on Windows

If Git for Windows is installed, the agent now runs commands in a real Bash shell, just as it does on a Mac. If Git isn't installed and something needs it, Multilo shows a **Download Git** button.

### Smaller updates on a Mac

Mac updates now download only the parts of the app that changed, so most updates are much smaller.

[Read on multilo.com](https://www.multilo.com/changelog/large-libraries-fewer-prompts)

## 2026-10-24

**Open several windows, side by side**

You can now work on more than one project at once, each in its own window.

### Two projects, two windows

- **File → New Window** (Ctrl+Shift+N, or ⌘⇧N on a Mac) opens an empty window.
- In the project switcher, choose **⋮ → Open in New Window**, or Ctrl/⌘-click a project.
- Each window has its own project, tabs, files and chat. A project that is already open elsewhere is marked **Other window**, and picking it takes you there.
- The **Window** menu lists your open windows. When you quit and reopen Multilo, every window comes back where it was.
- Settings → General has **Reopen windows** and **Open projects in a new window** if you want to change how this works.

### Move tabs between windows

- Drag a tab out of the window and drop it anywhere to give it a window of its own. Drop it on another Multilo window to move it there.
- Right-click a tab for **Move into New Window**, or to move it to another open window.
- **File → Open Recent** lists your recent projects. Ctrl/⌘-click one to open it in a new window.

### Each project keeps its tabs

Switching projects now puts away the tabs you had open and brings back the ones you left in the other project. Come back later and your files are open where you left them. If something isn't saved, Multilo asks first.

### A file explorer that works from the keyboard

The file explorer now has the arrow keys, Shift-select, Home and End, and type-to-jump: type a name to go to that file. **Ctrl+Z** (⌘Z) undoes a move, rename or delete, and dragging a file into another folder asks before it moves.

### Also in this update

- **Switching chats is instant**, even in long chats.
- **Review cards open on hover.** Rest the pointer on an AI change in your document to see its card with Accept and Dismiss. **Reject all** now works after a rewrite too.
- **Approving a plan** lets you choose how the work continues: in a new chat, with edits accepted automatically, or asking before each edit.
- **Copy** under an answer now copies the answer itself, with any code blocks kept as code.

[Read on multilo.com](https://www.multilo.com/changelog/several-windows)

## 2026-10-23

**More / commands, prompt history, Settings pages**

Small things that save time every day, in the chat box and in Settings.

### New / commands

Type **/** in the chat box to see them all.

- `/context` shows what is filling the chat's memory, in tokens by category, with a **Compact now** button. Clicking the ring beside the chat box opens the same panel.
- `/model` opens the model picker. `/model opus` or `/model GPT-6` switches straight away when only one model matches.
- `/resume` opens the chat list so you can jump back into any chat.
- `/clear` (or `/new`) starts a new chat. The old one stays in your list.
- `/usage` opens your usage and credits. `/agents` opens the Agents panel, and `/mcp` opens your MCP servers.

### Reuse an earlier prompt

Press **↑** in the chat box to bring back what you sent before, and **↓** to go forward again. This chat's prompts come first, then the rest of the project's. What you were typing is kept, so ↓ past the newest gives it back.

### Settings, page by page

Settings now has a sidebar with one page at a time, like General, Editor, Library, Privacy, Models, Agent and Memory, and a search box that looks through every page at once. Options nobody needed are gone.

### Your instructions, in every project

Settings → Customize → Instructions now lists **AGENTS.md · Global · all projects** first. Write how you like to work once ("use British English", "cite in APA 7"), and every chat in every project gets it, before the project's own instructions.

### Bring your MCP servers

If you set up MCP servers in Claude Desktop, Claude Code or Cursor, type `/mcp`, choose **Import…** → **Import from other apps**, tick the ones you want and import them. Each one starts, and a server that needs a sign-in asks for it.

### Updates that stay out of the way

When an update has downloaded, the Help menu says **Restart to Update**. If you'd rather not restart now, it installs when you quit, without reopening the app. You can also update from the sign-in screen.

[Read on multilo.com](https://www.multilo.com/changelog/slash-commands-and-settings)

## 2026-10-20

**Drag files, export chats, fork a conversation**

A set of everyday improvements to the two places you spend the most time in: your project's files and your chats.

### Drag and drop in the file explorer

- **Drag** a file or folder to move it. Hold **Ctrl** (**Option** on a Mac) to copy it instead. Hover over a closed folder and it opens so you can drop inside.
- If something with the same name is already there, Multilo asks before replacing it. The replaced item goes to the project's trash, and the notice has an **Undo** button.
- Right-click for **Cut**, **Copy** and **Paste**, or use Ctrl+X, C and V (⌘ on a Mac). Paste never overwrites anything. It adds " (1)" to the name instead.
- **Drag files out** of Multilo to your desktop, File Explorer or Finder, an email, or a website's upload box. Only files inside your project can be dragged out.

### Export a conversation

Type `/export`, click **Export conversation**, or choose **Export** from a chat's menu in the chat list. Then **Copy to clipboard** or **Save to file**. You get a Markdown file with every message and the full output of each step, ready to share with a supervisor or keep with your project notes.

### Fork a chat

Every message now has **Fork from here**, which continues in a new chat from that point while the original stays exactly as it was. It's the easy way to try a different direction without losing the one that's working. `/fork` copies the whole chat.

### Chats that name themselves

Multilo now writes a short title for each chat from your first message, so the chat list reads like a list of topics. Use `/rename` to give a chat your own name, or leave the name empty to have a new one written.

### One / menu for everything

Type **/** in the chat box for one menu of commands, skills and your saved prompts. It filters as you type, and you run a skill by its name, like `/literature-review`. Your saved prompts now follow you to every project, and skills kept in `.claude/skills` or `.agents/skills` folders load too.

### Messages waiting in the queue

When you type while the assistant is busy, your messages wait in a queue. Now you can **edit** a waiting message, which puts it back in the message box, and **drag to reorder** the queue. Pressing ↑ in an empty message box edits the latest one.

### Watch long commands as they run

A command that takes a while now shows its latest output and how long it has been running, with a **Move to background** button. A strip above the message box shows what's running in the background, and `/tasks` now lists the assistant's helpers too, with **Stop** and **Open**.

[Read on multilo.com](https://www.multilo.com/changelog/drag-files-export-fork-chats)

## 2026-10-17

**A mode for each chat, and runs that pick up again**

This update is about letting the assistant finish what you asked for, and making it easy to stay in charge while it does.

### A permission mode for each chat

Each chat now keeps its own mode: **Approve**, **Autopilot** or **Bypass permissions**. Set one chat to Autopilot for a long literature sweep and keep another on Approve while it edits your thesis. **Settings → AI Agent → Permission mode** is now the **Default for new chats**.

New installs start in **Autopilot**. Routine work runs straight through, but shell commands, installs, deletions, protected files and anything outside the project still ask first. If you already use Multilo, your mode hasn't changed.

### No more step limit

The **Max steps per agent task** setting is gone, and the assistant no longer stops partway through with a Continue card. A long task runs until it's done, or until you press **Stop** (or Esc). The per-task token budget is off unless you set one.

### Pick up where it stopped

If Multilo closes in the middle of a run, the chat now says **This run was interrupted when Multilo closed.** with a **Continue** button. Turn on **Continue interrupted runs after a restart** in settings and Multilo resumes on its own, as long as the restart is within an hour.

### Try again that keeps the work

- **Try again** now keeps what a failed turn had already done, instead of starting over.
- It appears after a network failure too, even on your very first message.
- **Copy request ID** gives support something to look up.
- When the AI provider rejects a request, you see the reason straight away.

### When a model flags a message

Some models refuse a message their safety system has flagged. A new setting, **Switch models when a message is flagged**, lets you choose: **Switch automatically** to another model from the same family, or **Ask each time**.

### For advanced users

- **Permission rules** (`/permissions`) shows every Allow, Ask and Deny rule in one place, for you, for this project and for your organisation. A Deny anywhere wins.
- **Command hooks** (`/hooks`) run your own commands at points in a task. A project's hooks run only in a trusted folder, after you've reviewed them.
- **Run commands in a sandbox** (`/sandbox`), on macOS, lets the assistant's shell commands run without asking, because they can only change files inside the project and can only reach websites you've allowed. It's off by default.
- Organisations can set these rules for everyone through Windows and macOS device management.

### Safer sign-in

Your sign-in is now tied to your device, with its key kept in your system's keychain, so a copied sign-in token is no use on another computer.

### Smaller fixes

- A file whose text can't be read no longer stops you sending the message.
- A setting you change mid-chat, such as turning on Web, applies to the next message.
- Failed steps are shown plainly in the chat.
- The assistant says what it's doing between steps.
- Python setup now asks inside the chat instead of in a separate window.
- On Apple Silicon Macs, Word conversions run natively, so macOS no longer warns about Intel software.

[Read on multilo.com](https://www.multilo.com/changelog/per-chat-modes-and-resume)

## 2.0.145 (2026-10-15)

**Plan mode, a live task list and email sign-in**

Multilo 2.0.145 is out for Windows and macOS. It changes how you start a big task, how you follow it while it runs, and how you sign in.

### Plan mode

Ask for a plan before anything changes. In plan mode the assistant reads your files and looks around, then proposes a plan. Nothing is edited until you approve it.

- **Turn it on** with **Shift+Tab** in the chat box, by choosing **Mode → Plan** in the chat box's settings menu (the sliders icon), or by typing `/plan`. A **Plan mode** chip in the chat box shows it's on. Click the chip, or press Shift+Tab again, to leave.
- **It stays on until you approve.** Reply to the plan with "drop step 3, keep the Methods" and the assistant revises the plan instead of starting work.
- **Edit the plan yourself.** Click **Edit** on the plan card, change what you like, then click **Approve & run**. Where your version differs from the assistant's, yours wins.
- **It can look before it plans.** Read-only commands such as `ls`, `grep` or `git log` run as usual. Any other command asks first, in every mode, Bypass permissions included.

### A live task list above the chat box

On longer jobs, the assistant's to-do list now appears above the chat box as **Tasks**, with a count such as *1/3 done*. Finished items are ticked and struck through, and the one in progress is shown in bold. Click the header to fold the list to one line that names the current task. Once every item is done and the run has finished, the list clears itself.

### Sign in with Google or email

The sign-in screen now offers two quick ways in:

- **Continue with Google** goes straight to Google's account picker in your browser.
- **Continue with email** stays in the app. Enter your email and Multilo sends you a sign-in link. Click it on this computer and you're in. Reading your email on another device? Enter the **6-digit code** from the same email instead.

If you're creating an account, click the link in the email the first time. **Other ways to sign in** still opens the website's sign-in page.

### Long chats that keep going

When a conversation gets close to the model's context limit, Multilo summarises the earlier part so the chat can continue. You can now see when that happens, and control it.

- A **Compacted conversation** line appears in the chat where it happened, with the size before and after. Click it to read the summary.
- Hover the context meter by the chat box to see where auto-compaction will happen. Once the context is 75% full, it offers **Compact now**.
- Type `/compact` to compact whenever you like, optionally followed by what to keep, such as `/compact focus on the methods`.
- **Settings → AI Agent** has an **Auto-compact** switch and an **Auto-compact at** setting. By default it compacts at 90% of the model's context window, and a number you set can only make it compact earlier.
- If a request turns out to be too long for the model, Multilo compacts the conversation and sends it again by itself, instead of failing.

### Approvals that fit how you work

The approval card now has four choices, on keys 1 to 4:

- **Allow** runs it once.
- **Allow "…" in this chat** stops asking for the rest of this chat. It's forgotten when you close the app.
- **Always allow "…" in** *your project* stops asking in every chat in that project, and nowhere else.
- **Decline**.

Also:

- An approval or plan card now waits for you, however long you're away. Before, it declined itself after five minutes. **Stop** closes it.
- In **Autopilot**, Multilo now asks before a tool from a connected app (MCP server) writes to an outside service, such as sending an email or creating an issue. Tools that say they only read still run without asking.
- Autopilot also asks before reading files outside your open projects.

### Find a chat by what was said in it

**Search sessions** (**Ctrl+K**, or **⌘K** on a Mac) now matches what was said in your chats, not only their titles. Each result shows the line that matched, so you can tell at a glance which chat found that dataset.

### Edit, retry and rewind keep your attachments

**Edit and resend**, **Run this message again**, **Try again** and **Rewind → Conversation only** now bring back the files, folders and images you attached, not only your words. Files are read again from disk, so you get their current version. An image pasted from the clipboard can't be brought back, and Multilo tells you which ones.

### Esc to stop

Press **Esc** to stop the assistant mid-run. Work that's already done is kept, and the assistant is told you interrupted it, so it checks where things stand before carrying on. If an approval card is open, Esc declines that card instead. The Stop button's tooltip now shows the shortcut.

### Clearer credit and plan messages

When your plan is what's stopping a reply, a notice above the chat box now says what happened and offers the button that fixes it:

- **You're out of credits**, with the date your credits reset.
- **You've used your included credits**, with **Turn on extra usage**.
- **You've reached your monthly spending limit**, with **Raise limit**.
- **Your plan is paused**, with **Resume plan**.
- **You've reached today's limit**, with the time it resets.
- **This model isn't included in your plan**, with the choice to upgrade or pick another model.

You also get a heads-up at 75% and 90% of your credits, with the reset date. If Auto is choosing lighter models to make your last credits go further, or a model you picked is no longer in your plan, the notice says so. And you won't see an **Upgrade** button if you're already on the top plan.

### Smaller changes

- **When a model declines a request** because its safety system flagged it, Multilo now says so and tries another model once, instead of reporting an empty reply.
- **Background commands**, such as a long analysis or a build, no longer stop after 30 minutes. They run until they finish or you close Multilo. Type `/tasks` to see what's running.
- **A chat you reopen, or restore from the archive,** comes back with its whole conversation, so the assistant still has your first request. Archived agent sessions are deleted 30 days after you archive them, and the Archived view says so.
- **Links in a document to a file on your computer** now open that file, and links with a folder or drive letter in them survive a save.

[Read on multilo.com](https://www.multilo.com/changelog/plan-mode)

## 2026-10-14

**Steadier chat, sharper PDFs and memory you control**

Alongside the bigger features, a long list of smaller changes landed between August and October. These are the ones you're most likely to notice.

### Memory you control

- A **Use memory** switch in **Settings → Agent memory**. When it's off, nothing is loaded into prompts and nothing new is saved. Your existing memories are kept until you clear them.
- Old memories are **archived, not deleted**, and can be **restored**.
- **Remember from chats** is now a simple choice: **Save automatically** or **Off**. The in-chat "Remember this?" cards are gone.

### Chat

- The assistant's questions come **one at a time** (*Question 2 of 3*), with Back and Next, and stay where they were asked in the conversation.
- A message you type while the assistant is working is **queued**, instead of stopping the run.
- Chats are **cleaner by default**. Turn on **Show agent detail** in Settings → AI Agent to see planning steps and per-step notes.
- Attachments **survive a restart**, and the assistant can **look at images** in your project when you use a model that supports images.
- Long chats keep far more of their history, and a **context meter** next to Send shows how much of the model's context is in use.
- Failed requests **retry automatically** and show the attempt count. If they still fail, there's a **Try again** button.
- Safe, read-only commands no longer ask for approval.

### Documents and PDFs

- **Scanned PDFs** can now be attached and read. When the assistant reads a PDF with a model that supports images, it also sees the page images, so figures and layout count.
- **Numbered citation styles** such as Vancouver, PLOS ONE and Cell no longer render every in-text citation as [1]. Same-author, same-year works now show 2020a and 2020b in the text as well as in the bibliography.
- Images in documents that showed as broken now display.
- Quarto and Pandoc `::: {.class}` blocks survive a save in the rich editor.
- Unsaved work is backed up shortly after you stop typing, including documents over 4 MB, which previously had no backup.
- An AI edit to an open document is now a single **Ctrl+Z** step.
- Creating a new Excel file from chat no longer fails with "File not found".

### Analysis

The assistant's Python code now runs in a **real Python environment on your computer** instead of an in-app sandbox, so real packages work, and a trusted project's own `.venv` is used when it has one. Code is shown for your approval before it runs.

### Around the app

- **New project** asks for a name, and the project is ready immediately.
- Settings, recent projects, theme and language that went missing after the 2.0.130 update are restored.
- Copy buttons across the app work again.
- The crash dialog now says what happened, and whether your unsaved work was backed up.
- **Stop** now ends a command and everything it started.
- What's New no longer pops up on a brand-new install.

[Read on multilo.com](https://www.multilo.com/changelog/chat-pdfs-memory-fixes)

## 2026-10-14

**Safer by default: signed updates, trusted folders**

Multilo's assistant can read files, run commands and install extensions on your computer. Over the past two months we've tightened the parts of the app that decide what it's allowed to do. Most of it is invisible, which is how it should be.

### Updates and extensions you can trust

- **Every app update must be signed** by Multilo and match the release record the app has verified for itself. An update that has been tampered with, isn't signed, or would install an older version is refused.
- **Official extensions and skills must carry Multilo's own signature.** Nothing can present itself as "official" without it.

### Trusted folders

Projects you open from elsewhere start in **Restricted Mode**: the terminal, version tracking, git hooks and the project's own MCP servers stay off until you choose **Trust This Folder**. Projects Multilo creates for you are trusted automatically, and stay trusted after a rename.

### Approvals that mean what they say

- **Always allow** now remembers the command it was given for, and shows it on the button.
- Commands that delete files **always ask**. There's no "always allow" for them.
- Changes to the assistant's own setup (its agents, skills, instructions and hooks, `AGENTS.md`, and your `.git` folder) always ask, unless you've switched on Bypass permissions.
- Code the assistant wants to run is shown on the approval card before you approve it.
- **Permission mode** (Approve, Autopilot or Bypass permissions) now lives in **Settings → AI Agent**, and Bypass asks you to confirm before it switches on.

### Signing in

- The sign-in paste box now takes a **short-lived one-time code** instead of a long-lived connection key.
- The app no longer accepts sign-in from old-style links, closing a way someone could sign you into their account without you noticing.
- Sign-in always uses the secure method, even when it's slow.

### Smaller hardening

- Your GitHub token is only ever sent to github.com.
- Extensions run under a stricter security policy.
- Network-share paths on Windows are refused.
- A project's memory folder is git-ignored automatically, so remembered notes aren't committed by accident.

[Read on multilo.com](https://www.multilo.com/changelog/safer-by-default)

## 2026-10-13

**Search your sessions, your chats and your tabs**

A long research project means a lot of conversations, a lot of open files and a lot of scrolling. These updates make it quicker to get back to whatever you were looking at.

### Sessions you can find

The **Sessions** list in the right sidebar now has:

- **Search sessions**, with tabs for All, Chats, Agents and Running.
- **Sort by** Last active, Date created, Title (A–Z) or Most messages.
- A menu on each session (⋯ or right-click) to **Pin**, **Rename**, **Archive** or **Delete** it, plus an archived view so finished work doesn't crowd the list.

### Find in chat

Press **Ctrl+F** in a conversation to search it. Matches update while a reply is still streaming, and the search also reaches older steps that aren't loaded on screen yet.

### Search your tabs

Click the **⌄** at the end of the tab bar, or press **Ctrl+Shift+A**, to search everything you have open, most recently viewed first, with unsaved files marked. The same list shows **Recently closed** tabs, and **Ctrl+Shift+T** brings back the last one you closed.

### Search across projects

The Projects pane now has **Files** and **Search** tabs, and search covers every project in your workspace at once.

### More room to think

- **Hide the editor** to give the chat the full width of the window.
- A reopened chat now returns to where you left off, with a **Scroll to bottom** button when you've scrolled up.

[Read on multilo.com](https://www.multilo.com/changelog/search-sessions-chats-tabs)

## 2026-10-13

**Connect other apps and data with MCP servers**

Multilo now supports **MCP**, the Model Context Protocol: the open standard many apps use to offer their tools and data to AI assistants. Add a server and the assistant can use what it offers, whether that's a reference service, a notes app, a lab database or your own scripts.

### Add a server in a few clicks

Open the chat box's **+** menu, choose **Connectors**, then **MCP servers → Add server**, and pick a type:

- **URL — a service on the web.** Paste the address the service gives you. If it needs you to sign in, a sign-in page opens in your browser.
- **Command — a program on this computer.** Enter the command that starts it.

Then choose where it applies: **All projects**, or **This project only**. A project-only server is saved with the project, so it travels with it.

### Stay in charge

- A server must be **approved** before it runs, and you can **Turn off** a server or **Sign out** of a web service at any time.
- A project's own servers run only after you **trust the project folder**, and a project can't reuse an approval you gave somewhere else.
- Servers can offer ready-made **MCP prompts**, and can ask you questions while a task is running.

### Before this

Adding a server meant editing a configuration file by hand, and only programs on your own computer were supported. Web services that need a sign-in weren't possible at all.

### Good to know

MCP is a power-user feature. Only add servers from sources you trust, the same way you'd only install software you trust.

[Read on multilo.com](https://www.multilo.com/changelog/mcp-servers)

## 2026-10-13

**Review every AI edit, change by change**

When the assistant edits your files, you now get one clear place to review what it did before you move on.

### Files changed

A bar above the chat box shows how many files the conversation changed, with **Keep all** and **Undo all**. Expand it to see each file, with new and deleted files marked, and then:

- **Keep** or **Undo** the changes to a single file,
- open the file or show its changes,
- or go one level deeper and **Keep** or **Undo** a single change inside it.

### Undo safely

- **Your own edits are kept separate.** If you typed in a file after the AI changed it, undoing the AI's change leaves your typing alone.
- **An undo can itself be undone**, so trying it costs nothing.
- If a change has moved since the AI made it, Multilo tells you it wasn't undone rather than guessing.

### Works with Rewind

The review bar is for deciding what to keep. **Rewind to before this message** is for going back in time. Together, nothing the assistant does to your files is final until you say so.

### Why it matters

An assistant that can edit a 40-page thesis needs a review step that's faster than rereading the whole thing. This one shows you exactly what changed, and lets you take back exactly the part you don't want.

[Read on multilo.com](https://www.multilo.com/changelog/review-ai-changes)

## 2026-10-10

**A built-in browser that you and Multilo share**

Multilo now has a **web browser built in**. Open a journal's author guidelines, a dataset portal or a submission system in a tab next to your draft, without switching apps.

### A tab like any other

Click the **globe** in the status bar at the bottom of the window to open a page. It has **Back**, **Forward**, **Reload** and an address bar, and **Open in your browser** hands the page to your usual browser whenever you'd rather finish there.

### The assistant can use it too

With **Web** switched on in the chat, Multilo can work in the same browser you see. It can open a page, read it, click, type into fields and take screenshots, so *find the author guidelines for this journal and check our word limit* is something it can actually go and do.

You stay in control:

- The first time the assistant wants to act on a site in a chat, it asks you: **Allow for this chat**, **Always allow** that site, or deny.
- Pages served from your own computer (localhost) don't ask.
- The assistant is instructed never to enter passwords or payment details, never to solve a CAPTCHA, and never to buy anything, create an account or submit something irreversible without your say-so.

### Good to know

- The address bar takes web addresses, not search terms.
- If Web is off in the chat, the assistant can't use the browser. You still can.

### Why it matters

A lot of research happens on websites that don't offer an API: journal guidelines, conference portals, data repositories, your university library's pages. Now the assistant can look at the same page you're looking at, instead of guessing from a search snippet.

[Read on multilo.com](https://www.multilo.com/changelog/built-in-browser)

## 2026-10-09

**Zotero, .bib files and smarter paper search**

Your references are the backbone of everything you write. This round of updates connects Multilo to where they already live.

### Zotero, from the chat

Ask about your Zotero library in plain language:

- *What do I have in Zotero on attention and working memory?*
- *Export my Thesis collection as BibTeX.*
- *Import these references, with their PDFs, into this project.*
- *Get the full text of that paper from Zotero.*

Multilo talks only to the Zotero app on your computer, through Zotero's own local connection, and nothing is sent anywhere. Searching and exporting only read. **Importing always shows you what would come across and asks first.**

You'll need Zotero 7 or later running, with *Settings → Advanced → "Allow other applications on this computer to communicate with Zotero"* turned on.

### Cite straight from your reference files

Add a **.bib**, **.ris** or **CSL-JSON** file to your project's library and every entry in it becomes its own citable reference. Ask the assistant to cite one by its key, its DOI or its place in the list. When it cites a PDF from your library, it now uses that paper's real metadata instead of guessing.

### Your library updates in seconds

PDFs and other files you add to `library/` are picked up within seconds. Before, it could take a few minutes for Multilo to notice them.

### Paper search ranked by relevance

When Multilo searches the academic databases, results from different sources are now merged **by relevance to your question** rather than by citation count, so a famous but off-topic paper no longer pushes the one you need off the list. **PubMed results now include abstracts.**

### Also fixed

Journal impact-factor badges and DOI lookups for library papers were fixed.

[Read on multilo.com](https://www.multilo.com/changelog/zotero-and-reference-files)

## 2026-10-07

**Dictation in 35 languages, right on your computer**

Dictation in Multilo used to understand English only. It now handles **35 languages**, and it's a lot easier to use.

### Pick your language

Go to **Settings → Speech & Voice → Dictation language** and choose from 35 languages, including English, Chinese, Hindi, Spanish, French, Arabic, Bengali, Portuguese, Russian, Urdu, Indonesian, German, Japanese, Turkish, Korean, Vietnamese and Italian. **Auto** follows Multilo's display language.

### Shortcuts

- **Ctrl+Alt+D** dictates from anywhere in the app.
- **Ctrl+I** (**⌘I** on Mac) dictates in the chat box.
- **Tap** to start and stop, or **hold** to talk and let go when you're done.
- **Ctrl+Alt+R** reads the newest reply aloud. Press it again to stop.

On a Mac, use Control+Option in place of Ctrl+Alt.

### See what it heard

Words go in where your cursor is. While you speak, the part still being recognised shows in grey and firms up as you go, and a **level meter** shows that the microphone is actually hearing you.

If the microphone is blocked, Multilo now tells you exactly where to switch it on, with a button that opens your system settings.

### On your device

Speech is transcribed by a model that runs on your computer. The first time you dictate, Multilo downloads the model and shows its progress. After that, it's ready straight away.

### Fixed along the way

- The microphone could be refused even after you'd allowed it.
- A stray "you" could appear in the chat box.
- The speech model no longer downloads again on every launch.

[Read on multilo.com](https://www.multilo.com/changelog/dictation-35-languages)

## 2026-10-03

**Rewind a chat, and restore earlier file versions**

Working with an AI assistant means sometimes wishing you hadn't asked. Multilo now lets you take things back: the conversation, the files, or both.

### Change a message after you've sent it

Every message you send has four actions:

- **Copy this message**
- **Edit and resend**, which reopens it in the chat box. Sending replaces everything after it.
- **Run this message again**
- **Delete this message and everything after it**

### Rewind to before this message

When a message led the assistant to change files, it also gets **Rewind to before this message**, with three choices:

- **Files and conversation** puts the files back and removes this message and everything after it.
- **Conversation only** removes the messages and leaves the files as they are.
- **Files only** puts the files back and keeps the conversation.

Rewinding the conversation puts your message back in the chat box, ready to edit or send again. Every file restore keeps the text it replaced, so you can get that back too.

### Restore an earlier version of any file

Right-click a file in the Explorer and choose **Restore version…** to see its recent versions, compare one with the current file, and restore it. Multilo keeps the last 40 versions of each text file for 14 days, whether the change came from you or from the AI.

### Get deleted files back

Deleted something by mistake? Press **Undo** on the notice that appears, or right-click your project and choose **Restore from trash…**. Deleted items are kept for 7 days, up to 50 of them.

### Good to know

A rewind doesn't reverse terminal commands or changes made in outside services. Those have already happened.

### Why it matters

Letting an assistant edit your thesis is only comfortable if you can undo it. Now every AI change has a way back, and so do your own.

[Read on multilo.com](https://www.multilo.com/changelog/rewind-and-restore)

## 2026-10-02

**Create PowerPoint, Excel and PDF files from chat**

Multilo can now **make and change real Office and PDF files** for you. Ask in the chat and the result is an actual `.pptx`, `.xlsx`, `.docx` or `.pdf` file in your project, ready to open in Office or any PDF reader.

### What you can ask for

- **PowerPoint.** *Turn this paper into a 10-slide deck for my lab meeting*, *make slides for my defense*, or work on an existing deck: fix a typo, change a slide, reorder or remove slides, or pull out its text, tables and speaker notes.
- **Excel.** *Put these results in a spreadsheet*, build a table from your data, or read an existing workbook sheet by sheet.
- **PDF.** Create or export a PDF, **merge** several, **split** one, extract pages 3–5, rotate pages, **fill in a PDF form**, or pull the tables out of one.
- **Word.** Converting between Word and Markdown now keeps **Zotero and Mendeley citation fields** in both directions, along with comments and figures, so a manuscript can make the round trip without losing its live citations. Multilo can also add comments anchored to exact text, reply to comments, and accept all tracked changes.

### Files that open cleanly in Office

Every Office file Multilo produces is checked against the official Office Open XML schemas, including Microsoft's own extensions, before it's handed back. That's the difference between a file that opens in PowerPoint and one that greets you with a repair prompt.

### How to use it

Ask in the chat with your project open. The first time, Multilo sets up its own Python environment, and it asks before downloading anything. A few steps, such as recalculating spreadsheet formulas, use LibreOffice if you have it installed.

### Why it matters

Research doesn't end in Markdown. Supervisors want Word, committees want slides, grant offices want PDFs, and your data lives in spreadsheets. The assistant that helps you write can now deliver the work in the format someone else is waiting for.

[Read on multilo.com](https://www.multilo.com/changelog/office-files-from-chat)

## 2026-09-27

**Learn Multilo: a hands-on guide inside the chat**

Multilo does a lot, and most of it lives behind a sentence you type. **Learn Multilo** is a short, hands-on guide that sits under the empty chat and walks you through the core of it by doing, not reading.

### Six steps

1. **Ask Multilo to write.** Describe what you need, and Multilo plans the work, searches your library and the academic databases, and writes straight into your document.
2. **Highlight text and ask for edits.**
3. **Find papers for your library.**
4. **Cite as you write.**
5. **Run an agent in one click.**
6. **Let Multilo work without stopping.** In Approve mode, Multilo asks before each change it makes. Switch to Autopilot and it works straight through the plan. It still asks before installing anything or running code.

### Show me, then try it

Every step has a **Show me** button that plays a short animated demo of the feature. You can pause it, step through it or enlarge it. Underneath are **try-it prompts**, such as *Make a research plan for my topic* or *Draft a literature review on sleep and memory*. Click one and it drops straight into the chat box.

Steps tick off as you go, and you can mark one done yourself. Finish them all and the guide tells you you're set.

### Out of the way when you're done

Hide the guide whenever you like. The **graduation cap** above the chat brings it back any time, which is handy when you want to show a colleague where something is.

Learn Multilo is available in all of Multilo's interface languages.

[Read on multilo.com](https://www.multilo.com/changelog/learn-multilo)

## 2026-09-21

**Add with AI: write at your cursor, then insert**

In the rich editor, the **+** on the small toolbar beside your cursor is now **Add with AI**. Describe what should go there, such as *a sentence linking these two paragraphs*, *a limitations paragraph* or *a definition of ecological validity*. Multilo writes it **at that exact spot**, not in a chat thread you'd then have to copy from.

### A draft, not an edit

The passage appears in a box at your cursor first. Your document is untouched until you decide what to do with it:

- **Insert** puts it in, exactly where you clicked.
- **Try again** writes a fresh version.
- **Discard** throws it away.

Not quite right? Type a refinement, like *make it shorter* or *add a citation*, and the draft is rewritten in place, still waiting for your OK.

### Lands where you clicked

Earlier versions could drop new text at the top of the document. The draft now goes exactly where your cursor was.

### How to use it

1. Open a document in Rich view and click where the new text should go.
2. Press **+** (Add with AI) on the toolbar that appears by your cursor.
3. Describe what to write, review the draft, and press **Insert**.

### Why it matters

Most writing help happens *beside* the document: you ask in a chat, copy the answer, find your place again and paste. Add with AI keeps you in the sentence you were writing, and keeps you in charge of what actually goes into your paper.

[Read on multilo.com](https://www.multilo.com/changelog/add-with-ai)

## 2026-08-13

**Todos: keep your task list inside the project**

Multilo now has a **Todos** extension — a one-click install from the marketplace that puts your task list *inside the project it belongs to*. No separate app, no second inbox, no copy of your thesis plan living in a note somewhere you'll forget to open. Your reading, your writing, your admin chores and your fieldwork all sit next to the papers they're about, in a panel you can open beside whatever you're working on.

### One line is the whole interface

There is no form to fill in. You type a sentence and the extension reads it as you go:

> Finish the Methods section @Writing !high #thesis tomorrow

- **`@Section`** files the todo under a heading — Writing, Reading, Analysis, Admin, Figures, Fieldwork, or anything you invent.
- **`!high`** sets the priority, and the row gets a chip so it stands out in a long list.
- **`#tag`** labels it — `#thesis`, `#submission`, `#lit-review`, `#data`, whatever your project actually runs on.
- **A plain date** — `tomorrow`, `2026-08-20` — becomes the due date.

Everything after the markers is the task. Nothing before it is a dialog box.

### What you get

- **A panel that lives beside your work** — open Todos from the right-hand rail, tick things off, and collapse the sections you're not in today. Your documents stay where they are.
- **Sections with counts** — each heading shows how many tasks are under it, so "what's left in Writing" is one glance, not a filter.
- **Drag to reorder** — priority is a chip, but order is yours. Pull the next thing to the top.
- **Filter and sort** — narrow a long list down to the tag, section, or due date you care about right now.
- **Link a task to the document it's about** — right-click a todo, choose *Link to this document*, and it remembers the chapter or paper you were editing when you wrote it.

### Your tasks stay yours

The list is stored **in the project itself**, in two files you can open: `todos.json` under `Multilo/multilo.todos/` is the source of truth, and a readable `Todos.md` is generated beside it. Not a database you can't reach, and not a server you have to trust. Keep the project in version control and your task list is versioned with it: you can diff it, branch it, and see what you were planning three weeks ago.

That also shows up in what the extension asks for. Todos requests exactly two permissions — `commands.register` and `workspace.activeFile`. No network access, no reach into your account, nothing that needs explaining. The desktop app verifies the package before it runs a line of it, and installing takes no account at all.

### How to get it

1. **Open Extensions** in Multilo — it's in the left sidebar under Home.
2. **Find Todos** in the catalog and click **Install**. It's 41 KB and it's free.
3. **Open the panel** from the right-hand rail and type your first line.

Todos is a first-party extension, works on Windows and macOS, and needs Multilo v2.0.125 or newer.

### Why it matters

A research project isn't one task, it's forty — chase the ethics letter, re-run the power analysis, rewrite the abstract to 250 words, tag every source in Zotero, book the September supervision meeting. Kept in a general-purpose to-do app, that list drifts away from the work: you close the app that has your papers in it to look at the app that has your plan in it. Kept in the project, the plan and the papers are the same thing — and the next thing to do is already open.

[Read on multilo.com](https://www.multilo.com/changelog/todos)

## 2026-08-12

**Translate, Change Tone and Trim: three new agents**

Three new agents joined the **Agents** library. Each runs on the document you have open, in a single pass, and follows the same rule: change the words, keep the scholarship.

### Translate

Translate a manuscript, paper or set of notes into **Chinese, Japanese, Korean, Spanish, French, German, Arabic, Urdu or Hindi**. It works on Markdown documents, PDFs, Word files, data files and slide decks.

The agent is told to preserve the things machine translation usually breaks:

- technical terminology, and the meaning behind it
- citations and references
- equations, numbers, units and symbols
- tables and the document's structure

It translates. It doesn't summarise, explain or quietly drop anything along the way.

### Change Tone

Rewrite a passage as **Professional, Conversational, Polite, Persuasive or Creative** without changing what it says. It's useful when the same findings need to become a cover letter, a lay summary, a reply to reviewers or a grant pitch. Facts, structure, citations and your intent stay where they are, and no new ideas get added.

### Trim

Cut a document by **10%, 20%, 25%, 30% or 35%**. Trim removes repetition, redundant explanations, filler sentences and wordy phrasing, but it keeps the evidence. Conclusions, citations and the document's structure are left alone, and it keeps your voice rather than flattening it.

It's the agent for the abstract that's 40 words over, or the chapter your supervisor asked you to tighten by a quarter.

### How to use them

1. Open the document you want to work on.
2. Open **Agents** and pick **Translate**, **Change Tone** or **Trim**.
3. Choose the language, tone or percentage, and run it.

The agents arrive through Multilo's live agent catalog, so there's nothing to install. They're already in your Agents list.

[Read on multilo.com](https://www.multilo.com/changelog/translate-change-tone-trim)

## 2026-07-04

**Mind Maps: turn papers into concept graphs**

Multilo now has a **Mind Map** extension — a one-click install from the marketplace that turns a research paper, or your entire library, into an **interactive graph of ideas**. Instead of scrolling a 30-page PDF to see how a paper hangs together, you get a map of its concepts, methods, and findings — and how they connect — that you can pan, zoom, and click.

### Two ways to map

- **A single paper** — open any PDF or document and generate a mind map of *that* paper: its sections, key concepts, methods, results, and the relationships between them. The fastest way to grasp the shape of an argument before you read every word.
- **Your whole library** — synthesize across *all* your sources into one map, so recurring themes, shared methods, and the links between papers surface visually. Perfect for a literature review, a proposal, or finding the thread that ties a reading list together.

### What you get

- **A real interactive graph** — pan, zoom, and click nodes to explore. Not a static image — a live map you can move through.
- **AI-built structure** — the extension reads the actual content of your sources and lays out concepts, methods, and findings with meaningful connections, not a generic template.
- **Grounded in your sources** — the map is built from what's actually in your papers, so it reflects what your library says.
- **Runs inside Multilo** — the map opens in its own in-app tab alongside your documents and chat. No export to another tool, no upload.

### How it works

1. **Install the extension** — open the marketplace inside Multilo and add **Mind Map** (it's free).
2. **Pick your scope** — a single open paper, or synthesize your whole library.
3. **Generate** — the agent reads your sources and builds the graph.
4. **Explore** — pan, zoom, and click through the concepts and how they connect, right in a Multilo tab.

### Why it matters

Reading is linear; understanding isn't. A mind map gives you the *structure* of a paper — or a whole field — at a glance, so you can see where the ideas sit relative to each other before you commit to a deep read. It's the fastest way to orient yourself in an unfamiliar paper, spot the gaps across a reading list, or plan the shape of your own argument.

### Try it

Open Multilo, head to the extensions marketplace, and install **Mind Map** — then open a paper and generate your first map.

[Read on multilo.com](https://www.multilo.com/changelog/mind-maps)

## 2026-06-22

**Video Overviews: narrated videos of your papers**

Multilo can now turn your project sources — research papers, PDFs, Word documents, notes, slides — into a **fully narrated, animated video overview**. Narration and rendering run on your computer. Pick a format and a voice, and the agent reads your sources, drafts a script, narrates it on-device, and assembles a 1920×1080 video that opens in an in-app tab.

### Three formats

- **Cinematic** — filmic look with letterbox bars, moody grading, kinetic typography, slow dissolves, film grain, and stronger Ken-Burns moves. Great for thesis defenses, lab open-day reels, and conference promo cuts.
- **Explainer** — clean, structured deck that connects the ideas across multiple sources. Good default for a paper walkthrough or a literature-review summary.
- **Brief** — a punchy, fast overview. A 60–90 second "what's in this paper" for a group chat, a lab channel, or a supervisor preview.

### What's new

- **Source-driven script** — the agent reads every selected source, extracts the actual claims and figures, and writes a scene-by-scene script based on what your sources say.
- **Figure intelligence** — native chart re-rendering, panel-by-panel reveals on multi-panel figures, and draw-on animations for vector diagrams. Your real figures become real animated visuals, not screenshots.
- **On-device narration** — pick from seven curated voices (Warm, Bella, Nicole, Michael, Puck, Emma, George — US and UK, female and male). Powered by Kokoro running locally on your machine; no audio leaves the device.
- **Arrow callouts and overlays** — the script writer plans where to point your attention frame by frame; the renderer draws arrows and highlights at the right beats.
- **Multilo watermark** — light brand mark in the corner so any reshares stay attributable.
- **Plays in an in-app tab** — the finished video opens in a Multilo tab with native controls. Export to MP4 to share, present, or upload.

### Steer the focus

Free-text focus field plus one-click chips to set the angle:

- *Summarize the key findings*
- *Explain the methodology*
- *Highlight limitations & future work*
- *Make it beginner-friendly*

Drop in your own focus and the script writer follows it.

### How it works

1. **Open the kickoff dialog** — pick **Video Overview** from the chat agents picker.
2. **Pick sources** — any combination of PDFs, .docx, .pptx, slides, markdown, or plain text from your project.
3. **Choose format and voice** — Cinematic / Explainer / Brief, plus one of seven on-device voices.
4. **Add focus (optional)** — type a sentence or click a suggestion chip to steer what the script emphasizes.
5. **Watch it build** — script → figure extraction → narration → render — every step shows live in the chat thread.
6. **Play in-tab and export** — the finished video opens in a Multilo tab. Export to MP4 when you're ready to share.

### Why it matters

A narrated video is a quick way to share what your paper is about. Reviewers, supervisors and lab-mates don't always have 25 minutes for a full read, but they have two for a Cinematic teaser. In Multilo it takes one dialog and a few minutes of rendering on your computer, and the video is based on your own sources.

### Use it for

- A 90-second teaser of your latest paper for your group chat
- A thesis-defense overview reel
- A literature-review video walking through five papers in one cut
- A conference promo for an accepted submission
- A study summary that lives in your project's `videos/` folder

### Try it

Open Multilo, pick a project with at least one paper or PDF, and choose **Video Overview** from the chat agents picker.

[Read on multilo.com](https://www.multilo.com/changelog/video-overviews)

## 2026-06-16

**Talk to your project: chat scoped to any folder**

Multilo's chat used to see your whole open document and your active library. Now you can scope a chat to **any folder, any file, or any collection of files** in the project — your library, your `results/` folder, your `notes.md`, a single PDF — and the AI only answers from what's inside that scope. Same chat surface, much sharper grounding.

### What's new

- **Talk to your library** — open a chat scoped to your project library and ask "what does my library say about X?" The answer cites only your indexed references, never the open web.
- **Talk to a folder** — right-click any folder in the Explorer pane (your `results/`, `data/`, `chapters/`, anywhere) and start a scoped chat. The AI sees every file inside it, recursively.
- **Talk to your notes** — point a chat at a single `notes.md` or `meeting-notes/` folder and pull out themes, action items, or open questions without re-reading the whole thing yourself.
- **Talk to one document** — scope a chat to a single PDF, `.docx`, or markdown file. Useful for long supervisor returns where you want to ask "what specifically did they ask me to change?"
- **Source-anchored answers** — every reply quotes the actual passages the AI used, with a click-through to the source line. No more wondering whether the model paraphrased a paper that was never in your library.

### How it works

1. **Pick the scope** — right-click a folder or file in the Explorer, or click the folder icon in the chat header to scope an existing thread.
2. **Ask anything** — type a question. Multilo semantically retrieves the relevant passages from inside the scope and answers from those.
3. **Click through any citation** — every quoted passage links back to the exact line in the source file. Verify the AI before you trust it.
4. **Mix scopes per turn** — within a single chat you can re-scope between turns. Ask the library first, then narrow to a specific paper.

### Why it matters

A scoped chat answers from the files you chose and quotes the passages it used, so you can check every answer against its source. If the files in scope don't cover the question, the chat says so.

### Use it for

- Asking your library a question before you write the next paragraph
- Mining a `notes/` folder for themes across a semester of meetings
- Pulling action items out of a long supervisor feedback document
- Summarising what's actually in a `results/` folder you haven't opened in weeks
- Asking a single dense PDF the question you'd ask its author

### Try it

Open any project, right-click a folder in the Explorer pane, and pick **Talk to this folder**. Or click the scope chip at the top of any chat to narrow it.

[Read on multilo.com](https://www.multilo.com/changelog/talk-to-your-project)

## 2026-06-07

**Inline suggestions that cite several sources**

When Multilo's inline AI suggests text that makes a factual claim, it now backs the claim with **as many library sources as the evidence supports** — not just the single strongest match. Each citation is visible right inside the suggestion preview, and you can hover or click any one to see the source passage before you decide whether to accept the edit.

### What's new

- **Multi-source citations per suggestion** — when two, three, or four library passages all back the same claim, the suggestion threads them all in. The bibliography agent collapses them to the right citation style on save.
- **Inline preview, no detour** — every cited source is readable in place from the suggestion popover. No flipping back to the library, no second window. Read the actual quoted passage, decide, accept.
- **Source attribution is per-claim, not per-paragraph** — if one paragraph makes two distinct claims, each claim gets its own citation set. You're never wondering which sentence a reference is supposed to support.
- **Citation style respected** — APA, IEEE, Harvard, MLA, and Chicago are all aware of multi-source citations. The formatter does the right thing whether your style wants `(Smith, 2024; Jones, 2023)`, `[12, 13]`, or numbered footnotes.
- **Library-first, web only when needed** — Multilo prefers sources already in your project library because you've already vetted them. Web sources only get suggested when nothing in your library covers the claim.

### How it works

1. **Trigger a suggestion** — write a line, pause, and the inline AI proposes the next sentence as usual.
2. **See every backing source** — the suggestion preview now shows every citation it intends to insert, with little chips you can hover for the source passage.
3. **Accept, edit, or reject per source** — drop a citation that doesn't fit, swap one for a better library match via Claim Check, or accept the full suggestion as-is.
4. **Saved as proper inline citations** — once accepted, the citations land in your `.docx` / `.md` formatted to your chosen style.

### Why it matters

Reviewers care about citation density and provenance, not single best-source convenience. A claim with three independent corroborating sources is *stronger* than the same claim with one. The suggestion shows every source it considered and lets you check each one before the edit lands, so each suggestion comes with an evidence trail you can review.

### Try it

Open any project with a populated library, start writing in a `.docx` or `.md` document, and watch a suggestion. If the claim is supported by multiple library passages, the preview will show every one.

[Read on multilo.com](https://www.multilo.com/changelog/multi-source-suggestions)

## 2026-06-03

**Full Draft Writer: research, draft and cite**

The Full Draft Writer is Multilo's first end-to-end autonomous document agent. You give it a topic and a target length; it researches your library and the open web, plans an outline, drafts the body section by section, and inserts citations as it goes. The result lands directly in your editor — already structured, already cited, ready to revise.

### What's new

- **Universal across document types** — research papers, essays, lab reports, literature reviews, long-form articles. Pick the kind from the kickoff dialog; the agent picks the right structure.
- **Real research pass, not template fill-in** — it queries your project library first, then web search, scoring sources for fit before quoting them.
- **Live citation insertion** — every claim is anchored to a source the moment it's written, not bolted on later.
- **Streams into your editor as it writes** — you watch the outline land, then the sections fill in. Stop or steer at any phase.

### How it works

1. **Research** — the agent reads your topic, mines your library for prior sources, and fans out web queries for gaps.
2. **Plan** — it proposes an outline; tweak headings before drafting begins.
3. **Draft** — sections fill in one at a time, using the same inline-suggestion engine you use day to day.
4. **Cite** — every paragraph that makes a factual claim gets an anchored citation in your chosen style — APA, IEEE, Harvard, MLA, or Chicago.

### Why it matters

Full Draft Writer uses Multilo's citation tools and your project library, so each reference in the draft points to a real source you can open and check. You get a structured, cited first draft quickly, ready for you to revise.

### Get started

Open the desktop app, pick a project, and click **Full Draft Writer** in the command palette or sidebar. Choose your document type, drop in a topic, pick a target length, and let it run.

[Read on multilo.com](https://www.multilo.com/changelog/full-draft-writer)

## 2026-06-01

**Edit Word documents with AI, save back as .docx**

Multilo now opens Microsoft Word (.docx) files directly. The original document loads into our AI-native markdown editor, where every agent — Claim Check, citation cleanup, bibliography, language polish, structure repair — works the same way it does on a fresh draft. When you're done, save back to .docx with formatting intact.

### What's new

- **Open any .docx as a first-class document** — coursework, thesis chapters, supervisor returns, journal templates, conference submissions. Multilo parses the structure (headings, lists, quotes, tables, footnotes, in-text citations) and renders it as clean markdown you can actually reason about.
- **Every agent works on your real document** — Claim Check verifies your citations, the bibliography agent reformats references to APA/IEEE/Harvard/MLA/Chicago, the language polish agent rewrites in your voice, the structure agent rebalances sections. They all read and edit the same markdown view.
- **Save back to Word, formatting preserved** — Ctrl/Cmd-S exports to .docx. Your supervisor never sees markdown — they see a Word document with your edits applied, headings still numbered, footnotes still anchored, citations still threaded.
- **No conversion round-trip** — you don't import, then export, then re-import. The document stays open as one file the entire session.

### How it works

1. **Open** — drag a .docx onto the Explorer pane or use File → Open. Multilo reads its headings, lists, tables, footnotes and citations and shows them in the markdown editor.
2. **Edit with AI** — pick any agent from the Library. It reads the open file as context, runs against the markdown, and shows its proposed edits inline. Accept or steer as you would on a fresh draft.
3. **Save** — Ctrl/Cmd-S writes the changes back to the original .docx. Headings, footnotes, tables, citations, and inline formatting are preserved.

### Why it matters

Word is the format most academic writing is shared in. Multilo opens a .docx as a document in its own right, lets project-aware agents read and edit the whole file, and saves it back with the citations, formatting and structure your reviewers expect. There's no copying paragraphs into a chat window and pasting the answer back by hand.

### Use it for

- Polishing a finished thesis chapter your supervisor returned with comments
- Reformatting a conference paper's citations to a different style
- Running Claim Check across an entire draft to verify every reference
- Rewriting a methodology section in plainer language without losing the structure
- Translating a paper into another language and saving back as a Word doc

### Get started

Open Multilo, drag a .docx into the Explorer pane, and pick any agent from the Library.

[Read on multilo.com](https://www.multilo.com/changelog/edit-word-documents)
