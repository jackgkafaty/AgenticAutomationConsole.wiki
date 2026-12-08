The Agentic Automation Console manages [GitHub Copilot agent automations](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10) across an organization. An agent automation tells Copilot cloud agent what to do (the prompt), when to do it (triggers such as a schedule, a new issue, or a failed workflow run), and how (model, reasoning effort, tools, and permissions). GitHub's UI manages automations one repository at a time. This app manages them across hundreds or thousands of repositories, and shows the effect of every change before it's made.

Every value on screen comes live from the GitHub REST API, except a run's activity, which comes from the Copilot API. The app never shows sample or cached data. [API reference](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/API-reference) lists every call it makes.

## The screens

```mermaid
flowchart TD
  connect["Log in<br/>with GitHub or a token, then an organization"] --> overview{"Overview<br/>logo, introduction, organization summary"}
  overview --> hub["View automations<br/>one list: filter, select, check every repository"]
  overview --> create["Create automation<br/>Configure → Repositories → Review → Deploy"]
  overview --> repos["Repositories<br/>eligibility and branch protection, export to CSV"]
  hub --> edit["Edit<br/>Edit → Review"]
  hub --> run["Run<br/>Review → Run"]
  hub --> delete["Delete<br/>Review → Delete"]
  hub --> follow["Run page<br/>status and a live timeline"]
  run --> follow
```

### Log in

The first screen shows the Copilot head over the console's name in Mona Sans, GitHub's typeface, and what it does, then **Login with GitHub** and **Login with a token** in GitHub's own style. After a few seconds the head says hello with a hop and looks around; picking a way to log in sets it to work for a moment, and then that step comes in, plain, with its own heading. With reduced motion, the head stays still and the step comes in at once.

**Login with GitHub** uses GitHub's device flow, as GitHub CLI does. The console shows a code, one box per character, with how long it stays valid; **Copy code and open GitHub** copies it and opens github.com/login/device, and while you authorize the console there, the dots travel toward GitHub. Once you've authorized it, the console notices on its own, then lists the organizations you belong to, with a filter when there are many and a field for any other organization. Choosing one checks it with GitHub and opens the console. The token GitHub issues lasts eight hours, and the console renews it before then.

**Login with a token** takes two steps:

1. **Organization.** Enter the organization's name, or paste its github.com address.
2. **Token.** Paste a fine-grained or classic personal access token. The app checks it right away:
   - [Get the authenticated user](https://docs.github.com/en/enterprise-cloud@latest/rest/users/users?apiVersion=2026-03-10#get-the-authenticated-user) confirms the token works and who it belongs to.
   - [Get an organization](https://docs.github.com/en/enterprise-cloud@latest/rest/orgs/orgs?apiVersion=2026-03-10#get-an-organization) confirms the token can see the organization.

Either way, the token stays in the page's memory and is never saved, so refreshing the page or choosing **Sign out** signs you out. **Switch organization** in the account menu goes back to choosing an organization, with the same login. Once you're connected, the app loads every repository in the organization in the background, fetching pages in parallel.

### Layout

The console looks like GitHub itself, in light or dark:

- **Header:** the app and the organization, a theme toggle, **Install app** when the browser supports installing it, and your avatar, which shows who you're signed in as and **Sign out**.
- **Tabs:** **Overview** and **Agent Automation**, with counts. On every page, the right end of the tab bar shows what's running: repositories loading (and which page), the branch protection check, your automations loading, and **Check every repository**. With nothing running, it shows how many repositories there are and how many are eligible. The tabs keep their room; on a narrow window the status is cut short with an ellipsis.
- **Sidebar:** on the Agent Automation tab, **View automations** and **Repositories**, with counts, and **Collapse sidebar** at the bottom to shrink it to an icon rail. The app remembers the choice.
- **Educational content notice:** a dark bar pinned to the bottom of the window on every page says the app is provided as is for educational purposes, isn’t an official GitHub application, and isn’t supported by GitHub, with a link to [GitHub Docs](https://docs.github.com). Choose **✕** to close it; it comes back every time you sign in or sign out, and after a refresh.
- The header, tabs, sidebar, and notice stay in place; only the page content scrolls. Nothing in them moves when you scroll over them.

### Overview

The landing page. It shows the app's logo and what the app does, with **View automations** and **Create automation**, and a summary of the organization: repositories loaded (with a progress bar while they load), how many are eligible, your automations, and how you're signed in.

### Create automation (mass deployment)

| Step | What happens |
| --- | --- |
| **1. Configure** | Fill in one form laid out like GitHub's own New automation page. It offers the triggers and tools GitHub lists, loaded from the organization's first eligible repository, because GitHub lists them per repository and they're the same across repositories. |
| **2. Repositories** | Pick target repositories from the full organization list, 50 per page. Search and filter by eligibility, or select every eligible repository at once. |
| **3. Review** | A quick check finds repositories that already have an automation with this name and type, from the list of your automations: the one already loaded, or else read again. Each repository is marked **Will create**, **Already exists**, or **Blocked**. **Check every repository now** also finds shared automations other people created. You can preview the prompt and the exact request body. |
| **4. Deploy** | Review always shows **Branch protection** for the selected repositories, with **Recheck** to ask GitHub again for just those repositories (for rules added since you signed in). When any have branch protection, it offers **Add Copilot cloud agent to the bypass list** (see below). Writes go to up to 6 repositories at once, paced to stay within GitHub's rate limits, with a live progress bar and a per-repository results ledger. If GitHub asks the app to slow down anyway, the run waits as long as GitHub asks instead of failing repositories, and the screen stays awake while it runs. You can pause, resume, or stop, and download a CSV report when it's done. |

The form follows GitHub's New automation page:

| Part | Fields |
| --- | --- |
| **Name and type** | A name (up to 70 characters; like GitHub's form, a longer name is flagged rather than cut off), the type (side by side), and an **Enabled** toggle. **Personal** automations are visible only to you, run as you, and are billed to you. **Shared** automations are visible to everyone with access to the repository, run as Copilot, and are billed to the repository owner. |
| **Triggers** | **Choose a trigger** opens a menu like GitHub's: Issues, Pull requests, Discussions, Security, and Automations each open a submenu of the triggers GitHub lists for the repository, sorted by name and shown with GitHub's icons, and **Schedule** sits below a divider. Triggers already added drop out of the menu. Each trigger is a card with its icon in GitHub's color for it (green for opened, purple for closed or merged, red for failures, and so on), its description, **Configured tools can change** (anything in the repository, or only the item that started the run), **Include activity from Copilot in the cloud**, and its filters, such as labels, paths, or a search query, under **More options**. Without a trigger, the automation runs only when started manually. |
| **Prompt** | What Copilot should do on each run, up to 10,000 characters, the limit GitHub's own form enforces; going over is flagged while you type, and nothing is cut off. The box is a hybrid Markdown editor: you type Markdown and it looks the way GitHub renders it (headings, bold and italics, code, quotes, lists with bullets, task list checkboxes you can click, links, and rules), with the marks showing, muted, only on the lines you're editing. The text is never rewritten, so what's saved is exactly what you typed. GitHub's shortcuts work: ⌘B bold, ⌘I italic, ⌘E code, ⌘K link, ⌘⇧. quote, and ⌘⇧7 and ⌘⇧8 lists (Ctrl on Windows and Linux); Enter continues a list, and pasting a link over selected text makes it a link. The model and reasoning effort pickers sit along the bottom of the prompt box. The model menu matches GitHub's: **Copilot Fusion** (GitHub picks the model) first, then models grouped as **Fast and cost-efficient**, **Versatile and highly intelligent**, and **Most powerful at complex tasks**, each with the provider logo GitHub shows, loaded from github.com. Hovering or arrowing to a model shows its cost per 1M tokens in AI credits (input, cached input, and output) and its max context. Scrolling the menu hides the cost card. If the token can read the organization's model policy, the menu offers the models it enables and lists the ones it disables, grayed out, under **Disabled by your organization**; an automation already on a disabled model shows a note. The Copilot head at the right of the prompt box, looking around as it does on github.com/copilot, opens **Improve prompt with GitHub Copilot**. Copilot rewrites the prompt so the cloud agent can follow it reliably: the goal first, explicit steps, what to do when something's missing or fails, and what each run should leave behind, keeping your requirements. While it works, the dialog shows the Copilot head looking around and **Improving your prompt** with three dots hopping in turn, and **Cancel** stops it. Copilot also reads the tools GitHub lists for the automation and suggests the permissions the new prompt needs: under **Suggested permissions**, every tool its steps need that isn't selected yet, including the ones for finding, reading, and follow-on actions such as marking a draft pull request ready before merging, each with Copilot's reason and the same **Read only** or **Can write** badge as the Permissions section, checked. Tools another tool can't work without are always included: **Commit and push changes** with **Create PR**, so the run can push the branch its pull request comes from, and **Read PR** and **Update PR draft state** with **Merge PR**. Copilot also reads the automation's event triggers, and when a run started by one still limited to the item that started it has to change more, such as merging into `main`, it suggests **Change anything in this repository** for those triggers (scheduled runs can already change anything). You review its version and choose **Replace prompt** (**Replace prompt and add *N* permissions** when some are checked) or **Try again**, or close the dialog to keep yours. Replacing the prompt applies what's checked and never removes a permission; when the current permissions cover the prompt, the dialog says so. Each improvement consumes AI credits from your Copilot plan, which the dialog says before you start, and it shows how many each one used and with which model. Dialogs center over the page's content, beside the sidebar. It needs a token Copilot accepts ([User guide](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/User-guide#for-improve-prompt-with-github-copilot)). |
| **Permissions** | Pick the tools the automation can use, with **Select all read-only** as a shortcut, or let **Improve prompt** suggest the ones the prompt needs. Each tool group sits under a rule with its own heading and a **Select all** at its right, which becomes **Clear** once every tool in the group is selected. Also set who can start event-triggered runs and whether **Continuous history** is on. |

### View automations

One list of the agent automations GitHub returns for the organization, so only repositories that actually have one appear. Filter by automation or repository name, or by type (**Shared**, **Personal**, or **Selected**). Each row shows the repository, trigger count, model, and last update, with **Edit**, **Run**, and **Delete**. An automation with a run going shows **Running** by its name; otherwise its row says how its last run ended, and when. **View run** opens the [run page](#run-page). **Refresh status** checks the automations on the current page again, their latest run and settings such as whether they're enabled, without reloading the list; automations deleted outside the console since the list loaded leave it. **Reload list** loads the list from GitHub again: your automations, or, after **Check every repository**, every repository again, with the list staying in view as each repository is checked. Tick rows, the header checkbox for the page, or **Select all *N*** to run or delete many at once. **Check every repository** adds shared automations other people created, and **New automation** opens Create.

### Edit

| Step | What happens |
| --- | --- |
| **1. Edit** | The same sectioned form as Create, filled in with the automation's current configuration, including its prompt. The type can't be changed after creation. |
| **2. Review** | A before-and-after table of every changed field, and the exact `PATCH` request. Trigger changes are listed setting by setting, such as **Configured tools can change: Anything in this repository → Triggering item only**. Only changed fields are sent, and saved changes show in the list right away. Right before saving, the app reads the automation again and makes only your changes to it, so anything someone else changed since you opened it stays. If they changed the same setting, nothing is saved, their changes are shown, and **Start from the latest version** reloads the editor. If someone else saves at the very same moment, whatever they took away or narrowed is made again, and the result says which of their other fields the save replaced. When the repository has rulesets, Review also shows **Copilot cloud agent on the bypass list**, switched on if the agent is already on every one of the repository's rulesets. Changing it adds or removes the agent when you save, even with no other changes. |

### Run

| Step | What happens |
| --- | --- |
| **1. Review** | The selection grouped by name and type, with the repositories each one is in, whose AI credits the runs use, and an optional **Context** of up to 10,000 characters that's added to each automation's prompt for this run only. |
| **2. Run** | Runs start up to 6 at once, paced to stay within GitHub's rate limits, with the same progress, pause, stop, and report controls as Deploy. Each result shows the task ID GitHub returned; GitHub creates the task in the background. Once every run has started, **View run** on a result opens its [run page](#run-page), which waits for GitHub to create the run. |

### Run page

**View run** on a row of the list, or on a result after **Run**, opens the automation's run page. It follows GitHub's own pages for issues and agent sessions.

| Part | What it shows |
| --- | --- |
| **Header** | The automation and its repository, a **Run** picker with its last 20 runs, newest first, each with its state, and **Open on GitHub** for the run's page on github.com. |
| **Status** | The run's state as a GitHub label (**Running** with a live dot, **Queued**, **Waiting for input**, **Completed**, **Failed**, **Timed out**, or **Cancelled**), when it started, how long it has run, the model, the AI credits it has used, and the branch it works on. A session error shows in red. |
| **Timeline** | What Copilot did, step by step: the automation's instructions, folded away, then each tool call as a row with its icon, what it did (such as **View routes/login.ts**, **Search the code**, or **Commit and push changes**), the command or details, whether it worked, and when. Open a row to see its output, the first 64 KB of it; edits show their patch as a diff. A problem the run reports about the automation, such as a missing permission, stands out in amber with its suggested fix. Copilot's own messages show as Markdown with its avatar. |
| **Live** | While the run is going, the page reads new activity every 3 seconds and follows it at the bottom, where the Copilot head looks around beside **Copilot is working**. Scroll up or open a step and it stops following; **Jump to latest** picks it up again. When the run ends, the timeline closes with how it ended and how long it took. |

Everything in the timeline is the agent's output, shown as text, or as Markdown without raw HTML and with images as text, so nothing from a run can load remote content. The activity comes from the Copilot API ([API reference](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/API-reference#copilot-api-for-following-runs)); if GitHub refuses the token for it, the page still shows the run's state and links to it on GitHub.

### Delete

| Step | What happens |
| --- | --- |
| **1. Review** | The selection grouped by name and type, with the repositories each one is in. Confirm by typing the organization name. |
| **2. Delete** | Deletions go up to 6 at once, paced to stay within GitHub's rate limits, with the same progress, pause, stop, and report controls as Deploy. Deleted automations leave the list when you go back. |

Every row is one automation, run or deleted by its own ID, so automations that share a name in one repository are listed and chosen separately.

### Repositories

In the Agent Automation sidebar. Every repository the token can see, 50 per page, with its visibility, your access, its last push, its **Branch protection** (**Yes** when any branch is protected by a classic branch protection rule or a ruleset), and whether it can hold automations. Search by name, filter by eligibility, and filter by **Branch protection: Yes** or **No** with the button next to the search box. **Unknown** means the token can't read the repository's branches.

GitHub's repository list doesn't include branch protection, so as soon as the list loads, the app checks every repository in the background, and the tab bar shows the progress. Each repository takes one REST request, four at a time within the app's 12 requests a second, a pace GitHub accepts without stalling; for 4,000 repositories that's about five and a half minutes. GraphQL batches were tried and were slower at that scale, because GitHub allows GraphQL only 60 seconds of server time a minute. Rows on screen, the repositories selected in Create, and **Recheck** take the next free request. The background check waits while fewer than 250 requests of the hourly quota are left, keeping the rest for your own actions, and the tab bar says **paused until** the reset time; hovering over it shows how many requests are left. The hourly limit is shared with everything signed in as you, such as GitHub CLI, so other tools can bring the pause sooner. When GitHub refuses requests for a rate limit, every request waits, and the tab bar says that too, with when checks go on. While your automations are found by checking each repository, the background check gives way so they load faster, and the tab bar says **waiting** (hover over it for why); rows on screen, selected repositories, and exports still go. Filtering and exporting reuse the answers and never ask GitHub twice ([List branches](https://docs.github.com/en/enterprise-cloud@latest/rest/branches/branches?apiVersion=2026-03-10#list-branches) with `protected=true`). The rows on screen, the repositories a filter matches, and the ones selected in Create or open in Edit go to the front of the line. Each repository is checked once per session; filtering, turning pages, and exporting reuse the answers.

With thousands of repositories, one full check uses much of a token's 5,000 requests an hour. So the app keeps each answer with GitHub's ETag in the tab's session storage (repository IDs, ETags, and yes or no; never the token). When you sign in again in the same tab, for example after a refresh, it asks GitHub whether each answer changed. Unchanged answers come back as `304 Not Modified`, which [doesn't count against the hourly limit](https://docs.github.com/en/enterprise-cloud@latest/rest/using-the-rest-api/best-practices-for-using-the-rest-api#use-conditional-requests). Nothing is shown until GitHub has answered.

**Export CSV**, just above the list on the right, downloads every repository the search and filters show, on every page, with the table's columns (see [Reports](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/User-guide#reports)). If the background check is still running, the download waits for it, with progress and **Cancel**; it never asks GitHub again for an answer it has.

### Letting Copilot bypass branch protection

Rules such as required reviews or signed commits can block the cloud agent's work. When Review finds repositories with branch protection, Create offers **Add Copilot cloud agent to the bypass list**, and Edit shows where the agent stands with a switch you can turn on or off. While deploying, or when an edit is saved, Copilot cloud agent is added to (or, in Edit, removed from) the bypass list of every branch ruleset in the repository, including ones that only protect the default branch. Rules for everyone else stay the same.

- Each ruleset's bypass list is read first and written back whole, with Copilot added, so no one already on it is dropped. A ruleset whose list can't be read isn't changed.
- Organization and enterprise rulesets cover many repositories, so they change only when **Also change organization rulesets** or **Also change enterprise rulesets** is ticked, and each changes once per run. Enterprise rulesets need an enterprise owner's classic token with the `admin:enterprise` scope.
- Classic branch protection rules have no bypass list Copilot can join, through the API or in GitHub's settings. They rarely matter, because Copilot only pushes its own `copilot/` branches and classic rules usually protect the default and release branches. If one does cover `copilot/` branches, [convert it to a ruleset](https://docs.github.com/en/enterprise-cloud@latest/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/converting-branch-protections-to-rulesets) in the repository's settings, then run the bypass again.
- The results say what changed in each repository.
- Repositories where the automation already exists still get the bypass when they have branch protection.
- GitHub documents adding Copilot cloud agent to a bypass list in the ruleset settings page. Through the API the app adds it as the GitHub App it works as, Copilot SWE Agent (`copilot-swe-agent`, app ID 1143301).

## Which repositories are eligible

A repository can host an automation only if all of these are true. Repositories that fail a rule stay visible, with the reason, but can't be selected.

| Rule | Reason shown |
| --- | --- |
| Not archived | Archived (read-only) |
| Not disabled | Disabled |
| Private or internal | Public Repo - Not supported |
| You have write, maintain, or admin access | You don’t have write access |

Automations also need Copilot cloud agent and automations enabled for the repository. GitHub reports those problems when the app tries to write.

## Safety built into every write

- **Preview first.** Nothing is written until the per-repository plan or change table is on screen.
- **No duplicates.** Before each create, the app lists that repository's automations again and skips it if a match appeared since the review.
- **Delete by ID only.** Each automation is fetched by ID right before it's deleted. If it was renamed or its type changed after you selected it, it's skipped.
- **No double writes.** If a connection drops mid-write, the app reads the current state first. A delete is retried only when it clearly didn't go through. A create is never sent again; it's reported as unconfirmed, so nothing is created twice.
- **Access taken away stays away.** If someone else removes or narrows a ruleset's bypass entry, or limits an automation, at the same moment as the app writes, the app makes their change again at once. It never adds or widens anything to settle a conflict: what they added is reported instead.
- **Runs aren't retried.** A run whose connection dropped is reported as unconfirmed instead of started again, since a retry could start a second run. A usage-limit response (`409`) stops the batch.
- **Typed confirmation.** Deletions need the organization name typed in first.
- **Pauses for review.** If GitHub rejects the configuration (`422`) or reports missing permissions, the run pauses so you can stop or continue. A rejected token (`401`) stops the run.
- **Rate-limit aware.** Every request shares a budget that stays under GitHub's secondary rate limit, and a rate-limit response holds every request until it lifts.
- **Full report.** Every run ends with a per-repository ledger and a CSV report.

## Good to know

- The agent automation API is in public preview, so GitHub may change it.
- [List automations for user](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-automations-for-user) returns only automations you created. Shared automations other people created show up when you choose **Check every repository**, which takes about 6 minutes for 4,000 repositories.
- Other people's personal automations are never visible to you.
- Edit changes one automation at a time.
- The app needs its local server, because GitHub's agent automation endpoints don't accept requests made directly from a browser. [Architecture](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Architecture) has the details.
