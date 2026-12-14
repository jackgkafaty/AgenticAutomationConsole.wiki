The Agentic Automation Console manages [GitHub Copilot agent automations](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10) across an organization. An agent automation tells Copilot cloud agent what to do (the prompt), when to do it (triggers such as a schedule, a new issue, or a failed workflow run), and how (model, reasoning effort, tools, and permissions). GitHub's UI manages automations one repository at a time. The console manages them across hundreds or thousands of repositories and shows the effect of every change before it's made.

Every value on screen comes live from the GitHub REST API, except a run's activity, which comes from the Copilot API. The console never shows sample or cached data. [API reference](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/API-reference) lists every call it makes.

## The screens

```mermaid
flowchart TD
  connect["Sign in<br/>with GitHub or a token, then an organization"] --> overview{"Overview<br/>logo, introduction, organization summary"}
  overview --> hub["View automations<br/>one list: filter, select, check every repository"]
  overview --> create["Create automation<br/>Configure → Repositories → Review → Deploy"]
  overview --> repos["Repositories<br/>eligibility and branch protection, export to CSV"]
  overview --> custom["Customizations<br/>define custom properties"]
  custom --> setvalues["Set values<br/>select repositories, then Edit properties"]
  hub --> edit["Edit<br/>Edit → Review"]
  hub --> run["Run<br/>Review → Run"]
  hub --> delete["Delete<br/>Review → Delete"]
  hub --> follow["Run page<br/>status and a live timeline"]
  run --> follow
```

### Sign in

The first screen shows the Copilot head above the console's name, set in Mona Sans (GitHub's typeface), and a short description of what the console does. Below them are the **Login with GitHub** and **Login with a token** buttons, in GitHub's style. After a few seconds, the head hops and looks around. When you pick a sign-in method, the head plays a short working animation, then that method's step replaces the first screen, under its own heading. With reduced motion, the head stays still and the step appears at once.

**Login with GitHub** uses GitHub's device flow, as GitHub CLI does. The console shows a code, one box per character, and how long it stays valid. **Copy code and open GitHub** copies it and opens github.com/login/device. While you authorize the console there, animated dots travel toward GitHub. The console detects the authorization on its own, then lists the organizations you belong to, with a filter when there are many and a field for any other organization. Choosing one checks it with GitHub and opens the console. The token GitHub issues lasts eight hours, and the console renews it before then.

**Login with a token** takes two steps:

1. **Organization.** Enter the organization's name, or paste its github.com address.
2. **Token.** Paste a fine-grained or classic personal access token. The console checks it right away:
   - [Get the authenticated user](https://docs.github.com/en/enterprise-cloud@latest/rest/users/users?apiVersion=2026-03-10#get-the-authenticated-user) confirms the token works and who it belongs to.
   - [Get an organization](https://docs.github.com/en/enterprise-cloud@latest/rest/orgs/orgs?apiVersion=2026-03-10#get-an-organization) confirms the token can see the organization.

Either way, the token stays in the page's memory and is never saved, so refreshing the page or choosing **Sign out** signs you out. **Switch organization** in the account menu takes you back to choosing an organization without signing in again. Once you're connected, the console loads every repository in the organization in the background, fetching pages in parallel.

### Layout

The console looks like GitHub, in a light or dark theme:

- **Header.** The console's name and the organization, a theme toggle, **Install app** when the browser supports installing it, and your avatar, which shows who you're signed in as and **Sign out**.
- **Tabs.** **Overview**, **Agent Automation** with its automation count, and **Customizations**. On every page, the right end of the tab bar shows what's running: repositories loading (and which page), the branch protection check, your automations loading, and **Check every repository**. When nothing is running, it shows how many repositories there are and how many are eligible. The tabs keep their space, so in a narrow window the status is cut short with an ellipsis.
- **Sidebar.** On the **Agent Automation** tab, **View automations** and **Repositories**, with counts. On **Customizations**, **Custom properties**, with a count, and **Set values**. **Collapse sidebar** at the bottom shrinks the sidebar to an icon rail, and the console keeps that choice.
- **Educational content notice.** A dark bar pinned to the bottom of the window on every page. It says the console is provided as is for educational purposes, isn't an official GitHub application, and isn't supported by GitHub, with a link to [GitHub Docs](https://docs.github.com). Choose **✕** to close it. It comes back every time you sign in or sign out, and after a refresh.

The header, tabs, sidebar, and notice stay in place, and only the page content scrolls. Nothing in them moves when you scroll over them. Dialogs center over the page content, beside the sidebar.

### Overview

The **Overview** tab is the landing page. It shows the console's logo and what it does, **View automations**, **Create automation**, and a summary of the organization: repositories loaded (with a progress bar while they load), how many are eligible, your automations, and how you're signed in.

### Create automation (mass deployment)

| Step | What happens |
| --- | --- |
| **1. Configure** | Fill in one form, laid out like GitHub's New automation page. GitHub lists triggers and tools per repository, but they're the same across repositories, so the form offers the ones GitHub lists for the organization's first eligible repository. |
| **2. Repositories** | Pick target repositories from the organization's full list, 50 per page. Search, filter by eligibility, branch protection, or a custom property value, show properties as columns, or select every eligible repository at once. |
| **3. Review** | A quick check finds repositories that already have an automation with this name and type, using your automations list (read again from GitHub if it hasn't loaded). Each repository is marked **Will create**, **Already exists**, or **Blocked**. **Check every repository now** also finds shared automations other people created. You can preview the prompt and the exact request body. |
| **4. Deploy** | Writes go to up to 6 repositories at once, paced to stay within GitHub's rate limits, with a live progress bar and a per-repository results ledger. You can pause, resume, or stop, and download a CSV report when it's done. |

Review always shows **Branch protection** for the selected repositories, with **Recheck** to check only those repositories with GitHub again (for rules added since you signed in). When any have branch protection, Review offers **Add Copilot cloud agent to the bypass list** (see below).

Review also has a **Custom properties** section, after **Branch protection**, where every property starts at **No change**. Values picked there are set once the automations are deployed, on every repository that has the automation, new or existing. That step sends up to 30 repositories per request and has its own progress and CSV report.

If GitHub still rate-limits the deployment, it waits as long as GitHub specifies instead of failing repositories. The screen stays awake while it runs.

The form follows GitHub's New automation page:

| Part | Fields |
| --- | --- |
| **Name and type** | A name and the type, side by side, and an **Enabled** toggle. As in GitHub's form, a name over 70 characters is flagged rather than cut off. **Personal** automations are visible only to you, run as you, and are billed to you. **Shared** automations are visible to everyone with access to the repository, run as Copilot, and are billed to the repository owner. |
| **Triggers** | Add triggers from **Choose a trigger**; each one becomes a card with its own settings and filters. Without a trigger, the automation runs only when started manually. |
| **Prompt** | What Copilot should do on each run, up to 10,000 characters, in a Markdown editor. The model and reasoning effort pickers sit along the bottom of the box, and the Copilot head at its right opens **Improve prompt with GitHub Copilot**. |
| **Permissions** | Pick the tools the automation can use (**Select all read-only** is a shortcut), or let **Improve prompt** suggest the ones the prompt needs. Each tool group has a divider, a heading, and a **Select all** at the right that becomes **Clear** once the whole group is selected. Also set who can start event-triggered runs and whether **Continuous history** is on. |

#### Triggers

**Choose a trigger** opens a menu like GitHub's. **Issues**, **Pull requests**, **Discussions**, **Security**, and **Automations** each open a submenu of the triggers GitHub lists for the repository, sorted by name and shown with GitHub's icons. **Schedule** sits below a divider. Triggers you've already added drop out of the menu.

Each trigger is a card with its icon in GitHub's color for it (green for opened, purple for closed or merged, red for failures, and so on) and its description. The card also has **Configured tools can change** (anything in the repository, or only the item that started the run), **Include activity from Copilot in the cloud**, and the trigger's filters, such as labels, paths, or a search query, under **More options**.

#### Prompt editor

The 10,000-character limit is the one GitHub's own form enforces. Going over is flagged as you type, and nothing is cut off.

The box is a hybrid Markdown editor. You type Markdown, and it looks the way GitHub renders it (headings, bold and italics, code, quotes, bulleted lists, task list checkboxes you can click, links, and rules). The Markdown marks show, muted, only on the lines you're editing. The editor never rewrites your text, so what's saved is exactly what you typed.

GitHub's shortcuts work: ⌘B bold, ⌘I italic, ⌘E code, ⌘K link, ⌘⇧. quote, and ⌘⇧7 and ⌘⇧8 lists (Ctrl on Windows and Linux). Enter continues a list, and pasting a link over selected text makes it a link.

#### Model menu

The model menu matches GitHub's. **Copilot Fusion** (GitHub picks the model) comes first, then models grouped as **Fast and cost-efficient**, **Versatile and highly intelligent**, and **Most powerful at complex tasks**. Each model has the provider logo GitHub shows, loaded from github.com. Hovering over a model or arrowing to it shows its cost per 1M tokens in AI credits (input, cached input, and output) and its max context. Scrolling the menu hides the cost card.

If the token can read the organization's model policy, the menu offers the models the policy enables and lists the ones it disables, grayed out, under **Disabled by your organization**. An automation already on a disabled model shows a note.

#### Improve prompt with GitHub Copilot

The Copilot head that opens this dialog looks around, as it does on github.com/copilot. In the dialog, Copilot rewrites the prompt so Copilot cloud agent can follow it reliably, keeping your requirements. The rewrite puts the goal first and spells out the steps, what to do when something is missing or fails, and what each run should leave behind. While Copilot works, the dialog shows the Copilot head looking around and **Improving your prompt** with three hopping dots. **Cancel** stops it.

Copilot also reads the tools GitHub lists for the automation and suggests the permissions the new prompt needs. **Suggested permissions** lists every tool the prompt's steps need that isn't selected yet, including tools for finding, reading, and follow-on actions such as marking a draft pull request ready before merging. Each one starts checked and shows Copilot's reason and the same **Read only** or **Can write** badge as the Permissions section. Tools that another tool can't work without are always included: **Commit and push changes** comes with **Create PR**, so the run can push the branch its pull request comes from, and **Read PR** and **Update PR draft state** come with **Merge PR**.

Copilot also reads the automation's event triggers. If triggers still limit their runs to the item that started them, but a run has to change more, such as merging into `main`, Copilot suggests **Change anything in this repository** for those triggers. Scheduled runs can already change anything.

Review Copilot's version, then choose **Replace prompt** (**Replace prompt and add *N* permissions** when some are checked), **Try again**, or close the dialog to keep yours. Replacing the prompt applies what's checked and never removes a permission. When the current permissions already cover the prompt, the dialog shows that.

Each improvement uses AI credits from your Copilot plan. The dialog notes this before you start and shows how many credits each improvement used, and with which model. Improving a prompt needs a token Copilot accepts ([User guide](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/User-guide#for-improve-prompt-with-github-copilot)).

### View automations

This page lists the automations GitHub returns for the organization, so only repositories that have one appear. Filter by automation or repository name, by type (**Shared**, **Personal**, or **Selected**), or, with **Property** next to the search box, by a custom property value of the automation's repository.

Each row shows the repository, trigger count, model, and last update, with **Edit**, **Run**, and **Delete**. While an automation has a run going, **Running** shows by its name. Otherwise, the row shows how its last run ended, and when. **View run** opens the [run page](#run-page).

To run or delete many at once, check rows or the header checkbox for the page, or choose **Select all *N***. **New automation** opens Create.

- **Refresh status** checks the automations on the current page again, including their latest run and settings such as whether they're enabled, without reloading the list. Automations deleted outside the console since the list loaded drop out of it.
- **Reload list** loads your automations from GitHub again, or, after **Check every repository**, checks every repository again. The list stays in view while each repository is checked.
- **Check every repository** adds shared automations other people created.

### Edit

| Step | What happens |
| --- | --- |
| **1. Edit** | The same sectioned form as Create, filled in with the automation's current configuration, including its prompt. The type can't be changed after creation. |
| **2. Review** | A before-and-after table of every changed field, with trigger changes listed setting by setting (such as **Configured tools can change: Anything in this repository → Triggering item only**), and the exact `PATCH` request. Only changed fields are sent, and saved changes show in the list right away. |

Right before saving, the console reads the automation again and applies only your changes, so anything someone else changed since you opened it stays. If they changed the same setting, nothing is saved, their changes are shown, and **Start from the latest version** reloads the editor. If someone else saves at the very same moment, the console reapplies anything they removed or narrowed, and the result lists which of their other fields your save replaced.

When the repository has rulesets, Review also shows **Copilot cloud agent on the bypass list**. The switch is on if the agent is already on every one of the repository's rulesets. Changing it adds or removes the agent when you save, even if nothing else changed.

### Run

| Step | What happens |
| --- | --- |
| **1. Review** | The selection grouped by name and type, with the repositories each one is in and whose AI credits the runs use. An optional **Context** of up to 10,000 characters is added to each automation's prompt for this run only. |
| **2. Run** | Runs start up to 6 at once, paced to stay within GitHub's rate limits, with the same progress, pause, stop, and report controls as Deploy. Each result shows the task ID GitHub returned; GitHub creates the task in the background. Once every run has started, **View run** on a result opens its [run page](#run-page), which waits for GitHub to create the run. |

### Run page

**View run**, on a row in the list or on a result after **Run**, opens the automation's run page. The page is modeled on GitHub's own pages for issues and agent sessions.

| Part | What it shows |
| --- | --- |
| **Header** | The automation and its repository, a **Run** picker with its last 20 runs (newest first, each with its state), and **Open on GitHub** for the run's page on github.com. |
| **Status** | The run's state as a GitHub label (**Running** with a live dot, **Queued**, **Waiting for input**, **Completed**, **Failed**, **Timed out**, or **Cancelled**), when it started, how long it has run, the model, the AI credits it has used, and the branch it works on. A session error shows in red. |
| **Timeline** | What Copilot did, step by step: the automation's instructions, folded away, then its tool calls and messages. |
| **Live** | While the run is going, the page checks for new activity every 3 seconds and follows it at the bottom, where the Copilot head looks around beside **Copilot is working**. Scroll up or open a step and the page stops following; **Jump to latest** starts following again. When the run ends, the timeline closes with how it ended and how long it took. |

Each tool call is a row with its icon, what it did (such as **View routes/login.ts**, **Search the code**, or **Commit and push changes**), the command or details, whether it worked, and when. Open a row to see the first 64 KB of its output; edits show their patch as a diff. A problem the run reports about the automation, such as a missing permission, stands out in amber with its suggested fix. Copilot's own messages show as Markdown with its avatar.

Everything in the timeline is Copilot's output. It shows as text, or as Markdown without raw HTML and with images as text, so nothing from a run can load remote content. The activity comes from the Copilot API ([API reference](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/API-reference#copilot-api-for-following-runs)). If GitHub rejects the token for that API, the page still shows the run's state and links to the run on GitHub.

### Delete

| Step | What happens |
| --- | --- |
| **1. Review** | The selection grouped by name and type, with the repositories each one is in. Confirm by typing the organization name. |
| **2. Delete** | The console deletes up to 6 automations at once, paced to stay within GitHub's rate limits, with the same progress, pause, stop, and report controls as Deploy. Deleted automations leave the list when you go back. |

Each row in the list is one automation, run or deleted by its own ID, so automations that share a name in one repository are listed and selected separately.

### Repositories

This page, in the **Agent Automation** sidebar, lists every repository the token can see, 50 per page. Each row shows the repository's visibility, its last push, its **Branch protection**, whether it can hold automations, and the custom properties picked under **Columns**, each in its own color like a GitHub label. Long names end in an ellipsis, and hovering over a name shows the repository's description. **Branch protection** is **Yes** when a classic branch protection rule or a ruleset protects any branch, and **Unknown** when the token can't read the repository's branches. Search by name, filter by eligibility, and use the buttons next to the search box to filter by **Branch protection: Yes** or **No**, or by a custom property value. When the table is wider than the page, scroll bars above the column headers and at the bottom of the window scroll it sideways.

GitHub's repository list doesn't include branch protection, so as soon as the list loads, the console checks every repository in the background and shows the progress in the tab bar. Each repository takes one REST request ([List branches](https://docs.github.com/en/enterprise-cloud@latest/rest/branches/branches?apiVersion=2026-03-10#list-branches) with `protected=true`). The console sends four at a time, within its budget of 12 requests a second, a pace GitHub accepts without stalling. For 4,000 repositories, that's about five and a half minutes. GraphQL batches were tried and were slower at that scale, because GitHub allows GraphQL only 60 seconds of server time a minute.

Each repository is checked once per session. Filtering, turning pages, and exporting reuse the answers instead of requesting them again. Some repositories go to the front of the line and take the next free request: the rows on screen, the repositories a filter matches, and the ones selected in Create or open in Edit. So do checks started by **Recheck**.

The background check pauses while fewer than 250 requests of the hourly quota are left, keeping the rest for your own actions. The tab bar then shows **paused until** with the reset time; hover over it to see how many requests are left. The hourly limit is shared with everything signed in as you, such as GitHub CLI, so other tools can make the pause start sooner. When GitHub rejects requests because of a rate limit, every request waits, and the tab bar shows that too, along with when checks resume.

While the console finds your automations by checking each repository, the background check gives way so they load faster, and the tab bar shows **waiting** (hover over it to see why). Checks for rows on screen, selected repositories, and exports still go ahead.

With thousands of repositories, one full check uses much of a token's 5,000 requests an hour. So the console keeps each answer with GitHub's ETag in the tab's session storage (repository IDs, ETags, and yes or no; never the token). When you sign in again in the same tab, for example after a refresh, the console checks with GitHub whether each answer changed. Unchanged answers come back as `304 Not Modified`, which [doesn't count against the hourly limit](https://docs.github.com/en/enterprise-cloud@latest/rest/using-the-rest-api/best-practices-for-using-the-rest-api#use-conditional-requests). Nothing is shown until GitHub has answered.

**Export CSV**, directly above the list on the right, downloads every repository the search and filters show, across all pages, with the columns listed in [Reports](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/User-guide#reports), including a column for each custom property any of them has a value for. If the background check is still running, the download waits for it and shows progress and **Cancel**. The export never requests an answer the console already has.

### Letting Copilot bypass branch protection

Rules such as required reviews or signed commits can block Copilot cloud agent's work. When Review finds repositories with branch protection, Create offers **Add Copilot cloud agent to the bypass list**. Edit shows whether the agent is on the bypass list, with a switch you can turn on or off. During deployment, or when you save an edit, the console adds Copilot cloud agent to (or, in Edit, removes it from) the bypass list of every branch ruleset in the repository, including rulesets that protect only the default branch. Rules for everyone else stay the same.

- The console reads each ruleset's bypass list first and writes it back whole, with the agent added, so no one already on it is dropped. A ruleset whose list can't be read isn't changed.
- Organization and enterprise rulesets cover many repositories, so they change only when you select **Also change organization rulesets** or **Also change enterprise rulesets**, and each one changes once per deployment or save. Enterprise rulesets need an enterprise owner's classic personal access token with the `admin:enterprise` scope.
- Classic branch protection rules have no bypass list the agent can join, through the API or in GitHub's settings. They rarely matter, because the agent pushes only its own `copilot/` branches and classic rules usually protect the default and release branches. If one does cover `copilot/` branches, [convert it to a ruleset](https://docs.github.com/en/enterprise-cloud@latest/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/converting-branch-protections-to-rulesets) in the repository's settings, then run the bypass again.
- The results show what changed in each repository.
- Repositories where the automation already exists still get the bypass when they have branch protection.
- GitHub documents adding Copilot cloud agent to a bypass list on the ruleset settings page. Through the API, the console adds it as the GitHub App it acts as: Copilot SWE Agent (`copilot-swe-agent`, app ID 1143301).

### Customizations

The **Customizations** tab manages the organization's [custom properties](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-organization-settings/managing-custom-properties-for-repositories-in-your-organization), the metadata rulesets can use to target repositories. It has two pages, **Custom properties** and **Set values**.

**Custom properties** lists the definitions by name. Each row shows the property's name, **Required** when it is, its description, type, default, how many allowed values it has, and whether repository admins can set it.
- **New property** and **Edit** open an editor that follows GitHub's own form. Saving sends the whole definition, because GitHub replaces it on every save.
- **Delete** asks for the property's name first, and says how many repositories have a value that will be cleared.
- Properties the enterprise defines are marked **Managed by your enterprise** and offer only **Set values**.
- **Export values** downloads a CSV with a row per repository and a column per property.

**Set values** is a grid of the organization's repositories and their values, 50 per page.
- **Columns:** the properties picked under **Columns** (saved per organization; the three used most show by default), each value in its property's color.
- **Narrowing:** search by name, or filter with **Property** by a value or by **Not set**.
- **Editing:** select repositories, or **Select all *N***, then choose **Edit properties**, or use **Edit** on one row.
- **The dialog:** it lists every property at **No change**, with the values the selected repositories hold now. **Set values** on a property's row puts that property first. The footer counts the repositories that will change, those that already match, and the requests needed, all from the values already loaded.
- **Applying:** the change runs with the same progress, results, and report as Deploy.

Values come with the repository list (see [API reference](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/API-reference#endpoints-the-app-uses), #3), so the grid, filters, and columns cost no extra requests. **Refresh values** reads every value again, for changes made outside the console. The definitions are read when the organization loads and again when **Custom properties** opens, with an ETag, so an unchanged list doesn't count against the rate limit.

When the token lacks `admin:org`, both pages say so at the top and turn off the buttons that change properties.

## Which repositories are eligible

A repository can host an automation only if all of these are true. Repositories that fail a rule stay visible, with the reason, but can't be selected.

| Rule | Reason shown |
| --- | --- |
| Not archived | Archived (read-only) |
| Not disabled | Disabled |
| Private or internal | Public Repo - Not supported |
| You have write, maintain, or admin access | You don’t have write access |

Automations also need Copilot cloud agent and automations enabled for the repository. GitHub reports those problems when the console tries to write.

## Safety built into every write

- **Preview first.** Nothing is written until the per-repository plan or change table is on screen.
- **No duplicates.** Before each create, the console lists that repository's automations again and skips the repository if a match appeared since the review.
- **Delete by ID only.** The console fetches each automation by ID right before deleting it, and skips it if it was renamed or its type changed after you selected it.
- **No double writes.** If a connection drops mid-write, the console reads the current state first. It retries a delete only when the delete clearly didn't go through. It never resends a create; it reports the create as unconfirmed, so nothing is created twice.
- **Access taken away stays away.** If someone else removes or narrows a ruleset's bypass entry, or limits an automation, at the same moment the console writes, it reapplies their change at once. To settle a conflict, it never adds or widens anything; it reports what they added instead.
- **Runs aren't retried.** A run whose connection dropped is reported as unconfirmed instead of started again, since a retry could start a second run. A usage-limit response (`409`) stops the batch.
- **Custom property values in batches.**
  - GitHub sets values on up to 30 repositories per request and applies each request all or nothing. When it rejects one repository by name, the console fails that repository and sends the rest again.
  - Setting a value twice changes nothing, so a request whose outcome is unknown is sent once more. A second unknown outcome is reported as unconfirmed.
  - Repositories that already show the new values aren't sent at all.
- **Typed confirmation.** Deletions need the organization name typed in first.
- **Pauses for review.** If GitHub rejects the configuration (`422`) or reports missing permissions, the batch pauses so you can stop or continue. A rejected token (`401`) stops the batch.
- **Rate-limit aware.** Every request shares a budget that stays under GitHub's secondary rate limit, and a rate-limit response holds every request until the limit lifts.
- **Full report.** Every batch ends with a per-repository ledger and a CSV report.

## Good to know

- The agent automation API is in public preview, so GitHub may change it.
- [List automations for user](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-automations-for-user) returns only automations you created. Shared automations other people created show up when you choose **Check every repository**, which takes about 6 minutes for 4,000 repositories.
- Other people's personal automations are never visible to you.
- Edit changes one automation at a time.
- Changing custom properties takes the `admin:org` scope. Without it, GitHub answers `404` rather than `403`, so the console checks the token's scopes and says so before you try.
- The repository list returns a required property's default the same way as a value set on the repository, so the console can't tell the two apart.
- The console needs its local server, because GitHub's agent automation endpoints don't accept requests made directly from a browser. [Architecture](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/Architecture) has the details.
