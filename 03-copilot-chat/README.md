# 03 — Copilot Chat

Copilot Chat is your starting point for research, brainstorming, and exploration. This is where you will begin the workshop's main project: building an AI Usage Guide for your department.

> **Prompts to Try:** Open the [copy-paste prompt exercises](./prompts.md) for this topic.

---

## What is Copilot Chat?

Copilot Chat is the conversational interface in Microsoft 365 Copilot. You access it at [m365.cloud.microsoft](https://m365.cloud.microsoft/) or through the Copilot icon in Microsoft 365 apps. It can:

- Search the web for current information
- Reference your Microsoft 365 files, emails, and calendar (with an M365 Copilot licence)
- Use different AI models including GPT and Claude Opus
- Generate text, summarise documents, and help you think through problems

---

## The Message Box — What Every Button Does

Before you start prompting, it helps to know what each control around the message box does.

### The + button (Add content)

![Add content menu](./images/add-content.png)

*Click + to attach content or switch to a specialist agent*

| Option | What it does |
|--------|-------------|
| **Add content** | Search and reference your M365 files, emails, meetings, or people directly in your prompt |
| **Upload images and files** | Attach a local file (PDF, Word, image) for Copilot to read and reference |
| **Attach cloud files** | Link a file from OneDrive or SharePoint |
| **Research a topic / Analyse data** | Hand the task to the Researcher or Analyst agent for deeper, specialist work |
| **More** | Further tools and agents available in your tenant |
| **Change data sources** | Choose which sources Copilot can use to ground its answer |

### Grounding — Work IQ on vs off

![Grounding toggle](./images/grounding.png)

*The Work IQ toggle (top left) controls where Copilot searches. When it is off, the label is struck through*

**Grounding** is the process of connecting an AI's response to a specific, trusted source of information rather than relying on its general training data alone. When Copilot is grounded, it retrieves real content from a defined source before generating a response — this is what makes its answers relevant to your actual work context rather than generic.

| Mode | What it searches |
|------|----------------|
| **Work IQ on** | Your Microsoft 365 data — emails, files, calendar, Teams messages, SharePoint — as well as the web |
| **Work IQ off** | The public internet only, via Bing |

**When to keep Work IQ on (Work mode):**
- Finding information from your own company files or emails
- Summarising a document stored in SharePoint or OneDrive
- Asking about a meeting, a colleague, or a recent project
- Drafting content that references your organisation's actual context

**When to turn Work IQ off (Web mode):**
- Researching external topics, industry best practices, or current events
- Looking up regulations, guidelines, or public information
- Comparing your approach against what other organisations do
- Any task where you need information beyond what your company has

For the research phase of this workshop, turn **Work IQ off** (Web mode) to gather information about AI guidelines and best practices. Turn it back **on** (Work mode) when you want Copilot to reference your actual company documents.

> **Important:** When in Work mode, Copilot only accesses data you already have permission to see. It respects your Microsoft 365 permissions — it cannot read files or emails that you do not have access to.

---

### Microsoft Graph — How Work Mode Knows Your Data

When Work IQ is on (Work mode), Copilot does not search your files the way Google searches the web. Instead, it uses **Microsoft Graph** — a unified API layer that sits across all your Microsoft 365 services.

Think of Microsoft Graph as a single connection point that links everything in your Microsoft 365 environment: your emails in Outlook, files in OneDrive and SharePoint, calendar events, Teams chats, contacts, and meeting transcripts. Rather than searching each service separately, Copilot queries Microsoft Graph once and gets a consolidated view of your work data.

**What this means in practice:**
- When you ask "what did we discuss in last Tuesday's meeting?", Copilot queries Graph for your calendar and any associated Teams meeting transcript
- When you ask "find the Q1 report", Copilot queries Graph for files across OneDrive and SharePoint that you have access to
- When you ask "what emails have I received from the finance team this week?", Copilot queries Graph for your Outlook data

**Why it matters for your AI Usage Guide:**
Your AI Usage Guide should acknowledge that Copilot in Work mode can see a broad range of company data — and staff should understand this so they are thoughtful about what they discuss and store in Microsoft 365. It is not a risk to be alarmed about, but it is context worth including in any responsible AI guideline.

### Suggestion chips and the Prompt Lab

![Suggestion chips](./images/prompt-gallery-2.png)

*Select Suggested below the message box for prompt ideas*

Select **Suggested** for ready-made starting points, then choose **Discover more prompts like these** to open the Prompt Lab.

### Voice input

![Start dictation](./images/start-dictation.png)

*Microphone button — speak your prompt instead of typing*

![Voice chat](./images/voice-chat.png)

*Sound wave button — have a full voice conversation with Copilot*

The **microphone** transcribes your speech into text in the message box. The **sound wave** icon starts a live voice conversation where Copilot responds out loud — useful for hands-free brainstorming.

---

## Prompt Controls and Output Controls

After you submit a prompt and receive a response, two sets of controls appear.

### Prompt controls (on your message)

![Prompt controls](./images/prompt-controls.png)

*Hover over your submitted prompt to see: edit, copy, and save*

| # | Button | What it does |
|---|--------|-------------|
| 1 | **Edit** | Edit your prompt and resubmit without retyping |
| 2 | **Copy** | Copy your prompt text |
| 3 | **Save prompt** | Save the prompt to *Your saved prompts* in the Prompt Lab |

### Output controls (on Copilot's response)

![Output controls](./images/output-controls.png)

*Controls on Copilot's response: copy, thumbs up, thumbs down, regenerate, and more options*

| # | Button | What it does |
|---|--------|-------------|
| 1 | **Copy** | Copy the full response to clipboard |
| 2 | **Thumbs up** | Mark the response as helpful (improves suggestions) |
| 3 | **Thumbs down** | Flag a response that missed the mark and say why |
| 4 | **Regenerate** | Generate another response |
| 5 | **More options (...)** | Share the response, edit in Pages, export to Word, or read aloud |

### Edit in Pages

![Edit in pages](./images/edit-in-pages.png)

*More options (...) → Edit in Pages → Add to new page*

**Edit in Pages** (in the **...** menu under a response) opens the response as an editable Copilot Page. Choose **Add to new page** to start a fresh page. This is how you move from research in Copilot Chat into the drafting phase in Topic 04.

---

## Other Features Worth Knowing

### Temporary chat

![Temporary chat](./images/temporary-chat.png)

*Temporary chat — this conversation will not be saved to your history*

Open the **...** menu and select **Start a temporary chat** to start a session that is not saved to your chat history and does not create memories. It still follows your organisation's retention policy.

### Privacy and compliance indicator

![EDP indicator](./images/edp.png)

*Hover over the green shield to see "Enterprise data protection applies to this chat"*

The green shield icon in the top bar indicates that your conversation is protected under your organisation's Microsoft 365 compliance and data governance policies — it is not used to train Microsoft's AI models.

### Recent pages

![Recent pages](./images/recent-pages.png)

*Access your Copilot Pages from Library → Outputs*

Open **Library** in the sidebar and select **Outputs** to find your Pages.

### Export to — save a response as a Word document

![Create document](./images/create-in-pages.png)

*More options (...) → Export to → Word*

**Export to** (in the **...** menu under a response) saves the response directly as a Word document — useful when you want to take your research notes out of Copilot Chat.

---

## The Prompt Lab

![Prompt Lab](./images/prompt-gallery-1.png)

*The Copilot Prompt Lab — search prompts and filter by Created by and Topic*

The Prompt Lab (formerly the Prompt Gallery) offers suggested prompts. Open **Suggested** below the message box, then choose **Discover more prompts like these**. Search or filter by **Created by** and **Topic**. You can also save your own prompts using **Save prompt** on a submitted prompt.

---

## Switching Models in Copilot Chat

Click the **Auto** button at the top left (next to Work IQ) to switch between AI models.

| Model | Best for |
|-------|---------|
| **Auto** | General use — Copilot decides the best approach based on your prompt |
| **Quick response** | Fast, concise answers when you do not need deep analysis |
| **Think deeper** | Complex reasoning, longer analysis, nuanced tasks |
| **Advanced reasoning (Experimental)** | The most complex, multi-step tasks |
| **Claude** | Writing, analysis, and nuanced reasoning — by Anthropic. Choose Sonnet or Opus |
| **GPT** | General tasks — by OpenAI. Expand to choose a specific version |

> **Workshop exercise:** Try the same research prompt in both Opus and GPT. Compare tone, depth, and structure. Which output would you use as a starting point for your AI Usage Guide?

---

## Workshop Scenario: Research Phase

Your task is to research and draft an **AI Usage Guide for your department**. This guide will help your team understand how to use AI tools responsibly and effectively at work.

Turn **Work IQ off** (Web mode) for this phase so Copilot can pull current information from the internet. Turn it back on later when you want to reference your own company documents.

See [prompts.md](./prompts.md) for the full set of research prompts to use in this phase.

---

## Copilot Workspaces — Keep Your Research in One Place

A workspace brings a project's shared goal, content and conversations together. Use one for research that continues across sessions or involves a team.

### Create a workspace

1. In the Copilot sidebar, open **Workspaces** and choose to create a workspace.
2. Name it, for example **AI Usage Guide research**. Optionally describe the work, add content or invite teammates, then select **Create**.

![Create a workspace](./images/notebooks-new.png)

 ### Add shared content

 In the workspace, open **Shared content** and select **Add content**. Choose **Work content**, **Upload**, **Links**, or **OneDrive** to add relevant material.

 ![Add workspace content](./images/notebooks-references.png)

 ### Set a shared goal

 Edit **Shared goal** to describe what the workspace is working toward. This gives teammates a common purpose for the project.

 ![Edit the shared goal](./images/notebooks-instructions.png)

 > **Try it:** Create an **AI Usage Guide research** workspace, add the [Data Privacy AI Acceptable Use Policy](./Data_Privacy_AI_Acceptable_Use_Policy.pdf) as shared content, and use it to continue the research prompts.

---

## Copilot Pages — The Link to Topic 04

Once you have useful research in Copilot Chat, you have two ways to move it into a document:

**Option 1 — Edit in Pages:** Click **...** under any response → **Edit in Pages** → **Add to new page** to open it as a live Copilot Page for collaborative editing.

**Option 2 — Export to Word:** Click **...** under the response → **Export to** → **Word**.

![Pages interface](./images/pages-interface.png)

*A Copilot Page in action — the chat continues on the left, the editable document on the right*

Topic 04 covers Copilot Pages in detail. The research you build here is the raw material you will shape into your AI Usage Guide draft there.

---

## Tips for Research in Copilot Chat

- Start broad, then narrow. Get a high-level overview first, then use follow-up prompts to go deeper on specific sections.
- Stay in the same conversation rather than starting new chats — Copilot builds on earlier context and your research stays connected.
- If Copilot cites sources in Web mode, check them. Live search results are usually accurate but not always — verify anything you plan to include in your guide.
- Save prompts that work well using the bookmark icon so you can reuse them in future sessions.
- Use the **Edit** button on your prompts to refine and resubmit without retyping from scratch.
- When you have enough research, use the consolidation prompt in [prompts.md](./prompts.md) to turn your notes into a structured outline before moving to Pages.
