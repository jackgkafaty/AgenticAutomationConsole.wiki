## What you need

- **Docker** to run the published image, or **Node.js 22.12 or later** to run the console and its local server from source.
- **A current browser**, such as Chrome, Edge, Safari, or Firefox.
- **A GitHub account** with write access to the target repositories. You sign in with GitHub, or with a token for that account, as described next.
- Private or internal repositories with Copilot cloud agent and agent automations enabled.

## Create a token

You need a token only for **Login with a token**, not for **Login with GitHub**.

### Fine-grained personal access token (recommended)

1. In GitHub, open **Settings → Developer settings → Personal access tokens → Fine-grained tokens**, then choose **Generate new token**.
2. Set **Resource owner** to the organization.
3. Under **Repository access**, choose the repositories you'll manage, or **All repositories**.
4. Under **Repository permissions**, set **Agent tasks** to **Read and write**. GitHub includes **Metadata: Read** automatically. For the **Branch protection** column, also set **Contents** to **Read-only**. To let Copilot bypass rulesets while deploying, set **Administration** to **Read and write**.
5. To manage custom properties, set **Custom properties** to **Admin** under **Organization permissions**.
6. Generate the token and copy it.

### Classic personal access token

Grant the `repo` scope. To manage custom properties, also grant `admin:org`.

### For Improve prompt with GitHub Copilot

**Improve prompt** calls GitHub Copilot with your token and consumes AI credits from your Copilot plan, so the token needs Copilot access. Copilot accepts an OAuth token, such as the one `gh auth token` prints, or a fine-grained token owned by your account (not the organization) with the **Copilot Requests** account permission. It doesn't accept classic personal access tokens ([Authenticating GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli)).

A fine-grained token can have only one owner, and the console's token is usually owned by the organization. The simplest way to cover both the organization and Copilot is to sign in with the token `gh auth token` prints.

### Optional: the organization's model policy

The console reads your organization's Copilot model policy once, when the organization loads. The model picker then offers only the models the policy enables, named exactly as the policy names them, and grays out the ones it disables.

Only organization owners can read the policy. To read it, a fine-grained token needs the **Administration** organization permission (read and write), and a classic token needs the `admin:org` or `repo` scope. When GitHub doesn't return the policy, the picker lists every model Copilot cloud agent supports, and a notice quotes GitHub's answer. [API reference](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/API-reference#token-permissions-per-endpoint) lists the permission for every endpoint.

> [!IMPORTANT]
> If the organization uses SAML single sign-on, authorize the token for it after you create it.

## Run the console

### With Docker

The published image holds the console unchanged, so you don't need Node.js or npm. It runs on Windows (Docker Desktop with Linux containers, its default), macOS (Intel and Apple silicon), and Linux.

1. Pull the image:

   ```sh
   docker pull ghcr.io/jackgkafaty/agentic-automation-console:latest
   ```

2. Start it:

   ```sh
   docker run --rm -p 127.0.0.1:4173:4173 ghcr.io/jackgkafaty/agentic-automation-console:latest
   ```

3. Open <http://127.0.0.1:4173>. Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop it.

To run it in the background, use `docker run -d --name agentic-automation-console -p 127.0.0.1:4173:4173 ghcr.io/jackgkafaty/agentic-automation-console:latest`. Stop and start it with `docker stop agentic-automation-console` and `docker start agentic-automation-console`. To use another port, change only the first port number, for example `-p 127.0.0.1:8080:4173`. To update, pull the image again and start a new container. [Container/README.md](https://github.com/jackgkafaty/AgenticAutomationConsole/blob/main/Container/README.md) has the details, including building the image yourself.

Keep `127.0.0.1` in `-p` so only your own computer can reach the console, the same as outside a container.

### From source

```sh
npm install
npm run dev     # development, with hot reload, at http://127.0.0.1:5173
```

Or run the production build, which you can install as a progressive web app:

```sh
npm run local   # builds, then serves at http://127.0.0.1:4173
```

Or serve the build with the same production server the container uses (Node.js 22.18 or later):

```sh
npm run prod    # builds, then serves at http://127.0.0.1:4173
```

To install the console, open <http://127.0.0.1:4173>, then choose **Install app** in the header (Chrome or Edge) or **File → Add to Dock** (Safari). The installed console has shortcuts for Create, Edit, and Delete. It still needs `npm run local`, `npm run prod`, or the container running to reach GitHub.

### Set up Login with GitHub

**Login with GitHub** uses the console's built-in OAuth App, so there's nothing to set up. To use an OAuth App your organization registers instead, for example to manage its approval under the organization's third-party access settings:

1. Register an OAuth App in the organization's settings or your own, under **Developer settings → OAuth Apps → New OAuth App**. Any homepage URL works. The form requires a callback URL, such as `http://127.0.0.1:4173`, though sign-in doesn't use it.
2. Check **Enable Device Flow**, then register it. Don't generate a client secret, because the device flow doesn't need one. **Expire user access tokens** can stay on, since the console renews the tokens.
3. Start the console with `AAC_GITHUB_CLIENT_ID` set to the OAuth App's Client ID: `docker run -e AAC_GITHUB_CLIENT_ID=<client ID> …`, or `AAC_GITHUB_CLIENT_ID=<client ID> npm run dev`.

A console with no client ID shows these steps when you choose **Login with GitHub**.

## Sign in

### Login with GitHub

1. Choose **Login with GitHub**. The console gets a code from GitHub and shows it.
2. Choose **Copy code and open GitHub**. GitHub's device page opens with the code already copied. Paste it, then choose **Authorize Agentic Automation Console**. The console detects the authorization within a few seconds, so there's nothing to copy back.
3. Choose one of your organizations, or enter another by name or github.com address. The console checks it, then opens **Overview**.

**Login with GitHub** requests the `repo`, `read:org`, and `admin:org` scopes. The first two give it what a classic token with `repo` has, and GitHub requires `admin:org` to change custom properties. If you signed in with an earlier version of the console, GitHub asks you to approve `admin:org` the next time. The token GitHub issues lasts eight hours, and the console renews it in the background before then. If an organization restricts third-party apps, an organization owner has to approve **Agentic Automation Console** once, under **Third-party access** in the organization's settings.

### Login with a token

1. Choose **Login with a token**.
2. Enter the organization name, or paste its github.com address, then choose **Continue**.
3. Paste the token, then choose **Connect**. The console checks the token against GitHub, then opens **Overview**. The tab bar shows repositories loading in the background.

Either way, the token stays only in the page's memory. Refreshing the page or choosing **Sign out** clears it. To work in another organization, choose **Switch organization** in the account menu. It goes back to choosing one, without signing in again.

## Deploy one automation to many repositories

1. On **View automations**, choose **New automation** (or **Create automation** on **Overview**).
2. **Configure.** Fill in the form:
   - **Name and type.** Give the automation a name and choose its type. **Shared** is visible to everyone with access to the repository and runs as Copilot. **Personal** is yours alone and runs as you.
   - **Triggers.** Use **Choose a trigger**, then point to a kind of event (Issues, Pull requests, Security, Automations) and pick one from its submenu, or pick **Schedule**. Set what its tools can change and whether Copilot activity counts. Open **More options** for filters.
   - **Prompt.** Describe what the agent should do, in Markdown if you like. The box styles your Markdown as you type, the way GitHub renders it, and GitHub's shortcuts work, such as ⌘B for bold and ⌘K for a link. Pick the model and reasoning effort along the bottom of the prompt box, or leave the model on **Copilot Fusion** to let GitHub choose. Hover over a model to see what it costs per 1M tokens and its max context.

     To tighten the prompt, select the Copilot head at the right of the prompt box, then **Improve prompt**. Copilot rewrites the prompt for Copilot cloud agent and suggests the permissions it needs: tools, plus **Change anything in this repository** when an event-triggered run has to change more than the item that started it, such as merging into `main`. The suggestions appear under **Suggested permissions**, checked, each with its reason. Review the new prompt and the suggestions. Uncheck any you don't want, and the button reads **Replace prompt and add *N* permissions**. **Replace prompt** puts the new prompt in the box, where you can still edit it. Nothing you've already selected is removed. Each improvement consumes AI credits.
   - **Permissions.** Choose tools, who can start event-triggered runs, and whether continuous history is on. Each tool group has a **Select all** at the right of its heading (**Clear** once they're all selected).

   Choose **Choose repositories**. The page highlights any problems and scrolls to the first one.
3. **Repositories.** Search, filter, and select repositories, 50 per page. To target only protected repositories, set **Branch protection** to **Yes** next to the search box. To target repositories by a custom property value, use **Property**, and pick which properties show in the table with **Columns**. To deploy everywhere, choose **Select all *N* eligible**, then **Continue**.
4. **Review.** The plan marks each repository **Will create**, **Already exists**, or **Blocked**:
   - To include shared automations other people created, choose **Check every repository now**.
   - Expand **Prompt** or **API request** to see exactly what will be sent.
   - **Branch protection** shows whether the selected repositories have it. Choose **Recheck** to query GitHub again for just those repositories, for example after you add a ruleset. If any have branch protection, turn on **Add Copilot cloud agent to the bypass list** so Copilot can push its branches there. Check **Also change organization rulesets** or **Also change enterprise rulesets** only if you mean to exempt Copilot everywhere those rulesets apply.
   - **Custom properties**, after **Branch protection**, sets custom property values on the repositories you deploy to. Every property starts at **No change**. Pick a value, or **Unset**, for each one to change.
5. **Deploy.** Watch the progress bar and results ledger fill in.
   - **Pause** stops after the current repository. **Stop** ends the run.
   - If GitHub rejects the configuration, the run pauses so you can **Stop** or **Continue with the rest**.
   - Choose **Download report (CSV)** when the run ends.
   - If you picked custom properties, the console sets them once the automations are deployed, on every repository that has the automation, including those where it already existed. That step has its own progress and **Download report (CSV)**.
   - Back on the list, the automations you just created are already there, and the rest of the list isn't loaded again.
   - **Large runs.** Each repository uses about 6 of the 900 points a minute GitHub allows (a check before the write, then the write), so the console creates about 120 automations a minute. That's about 35 minutes for 4,000 repositories. GitHub also limits how much content an account creates, generally to about 80 requests a minute and 500 an hour. If GitHub applies that limit to automations, the run waits each time and takes hours instead, but no repository fails because of it. Keep the tab open, because the token exists only there, and visible, because browsers slow down background tabs. The console keeps the screen awake during the run.

## Work with automations

Open **Agent Automation**, or choose **View automations** on **Overview**. The list shows what GitHub returns for the organization, which is every automation you created. Filter by name or type, or choose **Property** next to the search box to show only repositories with a given custom property value.

With thousands of automations, GitHub takes about 2 minutes for each batch. Meanwhile, the console checks repositories directly, several at once, so yours start showing within seconds. A progress bar above the list shows how many of yours have been found and how many repositories have been checked. Once every repository is listed, it also shows about how long is left at the current pace. The count in the tab bar grows too, and you can filter and act on the automations already listed.

While they load, a search covers the automations found so far, and the list's header says so, such as *6 of 52 automations match so far*. Repositories whose names match your search are checked first, so the results fill in within seconds. The progress bar shows when all the matching repositories have been checked.

If GitHub's list fails, the console checks every repository instead, so the list still completes, in about five and a half minutes for 4,000 repositories.

To include shared automations other people created, choose **Check every repository**. Its progress also shows in the tab bar.

To see how runs went, or to pick up a change made elsewhere, without reloading everything, choose **Refresh status**. It checks the automations on the current page again. **Reload list** loads the list again as it's shown: your automations, or every repository after **Check every repository**. The list stays in view while the console checks each repository again, and **Stop checking** puts it back as it was.

### Edit one

1. Choose **Edit** on its row, or its name.
2. Change what you need, then choose **Review changes**.
3. Check the before-and-after table, then choose **Save changes**. The console sends only the changed fields.
   - If the repository has rulesets, **Copilot cloud agent on the bypass list** shows whether the agent is already on them. Switch it on to add the agent, or off to remove it. The change applies when you save. With no other changes, the button reads **Add to the bypass list** or **Remove from the bypass list**.

### Run some

1. Choose **Run** on a row, or select rows and choose **Run** in the list header.
2. Check the list, which groups the selection by name. Optionally, add **Context** for this run only.
3. Choose **Run *N* automations**, then watch each one start. Each result shows the task ID GitHub returned. Once every run has started, choose **View run** on a result to follow that run.

### Follow a run

1. Choose **View run** on a row. An automation with a run in progress shows **Running** next to its name.
2. Watch the timeline. New steps appear every few seconds, and the page follows them. Scroll up to read, then choose **Jump to latest** to follow again.
3. Open a step to see its output. Choose another run in the **Run** picker, or **Open on GitHub** for the run's page there.

### Delete some

1. Choose **Delete** on a row, or select rows and choose **Delete** in the list header. To remove one automation from many repositories, filter by its name, then choose **Select all *N* matching**.
2. Check the list, which groups the selection by name. Type the organization name, then choose **Delete *N* automations**.
3. Watch the progress, then choose **Download report (CSV)** or **Back to automations**.

## Export the repository list

1. Open **Agent Automation**, then **Repositories** in the sidebar.
2. Narrow the list if you like: search, choose **All**, **Eligible**, or **Not eligible**, set **Branch protection** to **Yes** or **No**, or filter by a custom property with **Property**.
3. Choose **Export CSV**, above the list on the right. The export includes every repository the filters show, on every page, with a column for each custom property any of them has a value for. Branch protection comes from the check that starts when you sign in. If it's still running, the file downloads as soon as it finishes, or you can choose **Cancel**.

## Manage custom properties

Custom properties are metadata an organization defines for its repositories, such as an owner or how critical a repository is. Rulesets can target repositories by their values. Open **Customizations** in the tab bar to manage them.

Changing custom properties takes the `admin:org` scope, or **Custom properties: Admin** on a fine-grained token. Without it, both pages say so at the top, and the buttons that would change something are turned off.

### Create or edit a property

1. On **Custom properties**, choose **New property**, or **Edit** on a property's row.
2. Fill in the form, which follows GitHub's own:
   - **Name.** Letters, numbers, and `_ - $ #`, up to 75 characters. It can't be changed later.
   - **Type.** **Text**, **Single select**, **Multi select**, **True or false**, or **URL**. The select types need their allowed values, up to 200. Text can have a pattern (RE2 syntax) that values must match.
   - **Allow repository actors to set this property** lets people and apps with the repository's custom properties permission set its value there.
   - **Require this property for all repositories** needs a default value, which every repository without its own value shows. **Require explicit values** makes anyone who sets properties, creates a repository, or transfers one choose a value.
3. Choose **Create property** or **Save property**. GitHub replaces the whole definition on every save.

Properties your enterprise defines say **Managed by your enterprise**. You can set their values here, but not edit them.

### Set values on many repositories

1. Choose **Set values** in the sidebar, or **Set values** on a property's row, which puts that property first.
2. Narrow the list if you like: search by name, filter by a value (or **Not set**) with **Property**, and pick which properties show as columns with **Columns**.
3. Select repositories, or choose **Select all *N***, then **Edit properties**. For one repository, choose **Edit** on its row instead.
4. Every property starts at **No change**, showing what the selected repositories hold now. Pick a new value for each property to change, or **Unset** to remove the value so the default shows. The footer says how many repositories will change, how many already match, and how many requests that takes.
5. Choose **Apply to *N* repositories**, then watch the progress. The console sends up to 30 repositories per request, three requests at a time. Repositories that already have the new values show as skipped. Choose **Download report (CSV)** when it ends.

The values come with the repository list the console loads when you sign in. To pick up changes made elsewhere, choose **Refresh values**.

### Delete a property

Choose **Delete** on its row, type the property's name, then choose **Delete property**. This removes the property and clears its value on every repository.

### Export values

On **Custom properties**, choose **Export values**. The CSV has a row for each repository and a column for each property.

## Reports

Create, Run, and Delete each produce a CSV report with these columns:

| Column | Contents |
| --- | --- |
| Automation | Run and Delete: the automation's name |
| Repository | `owner/name` |
| Result | **Succeeded**, **Skipped**, **Failed**, or **Uncertain**. Create also lists repositories it didn't attempt, with the reason, such as *Not deployed: Already exists*. |
| Details | What happened, in plain language |
| Automation ID | The created, existing, or deleted automation's ID. Run reports a **Task ID** instead. |

Setting custom properties, on **Set values** or in Create, produces a CSV report with **Repository**, **Result**, **Details**, and a column for each property set, holding the value written or **Unset**.

The **Repositories** export (`repositories-<organization>-<date>.csv`) has these columns:

| Column | Contents |
| --- | --- |
| Repository | `owner/name` |
| Description | The repository's description |
| Visibility | **Public**, **Private**, or **Internal** |
| Your access | Your role in the repository |
| Last push | The time of the last push, in UTC (ISO 8601) |
| Branch protection | **Yes**, **No**, or **Unknown** when the token can't read the repository's branches |
| Eligibility | **Eligible**, or why the repository can't hold automations |
| URL | The repository's address on GitHub |
| One column per custom property | The repository's value. A property gets a column when any exported repository has a value for it. |

## Troubleshooting

| You see | What it means | What to do |
| --- | --- | --- |
| **Checked all N eligible repositories** | The console checked every eligible repository directly. That finds every automation of yours it can change, whether or not GitHub's own list of them came through. With thousands of automations, that list can fail with a `504`. | Nothing. The list is complete. Repositories that aren't eligible (public, archived, disabled, or read-only for you) aren't checked, and the message says how many. |
| **N repositories couldn't be checked**, or **Checking stopped early** | A repository's check failed, even on a second try at the end, or checking stopped, such as when GitHub rejects the token | Choose **Reload list** to try again. The message names the first repository and why, since automations there may be missing. |
| *Stopped after N automations*, or *Couldn’t load your automations* | GitHub refused a page of your automations, or took more than five minutes for one | Choose **Try again**. The automations already listed stay until then. |
| The list is missing an automation you expect | It's a shared automation someone else created | Choose **Check every repository**. |
| *This GitHub API route is not available through the app’s local server* | A page left open while the console was updated requested something the new version reads another way | Reload the page and sign in again. |
| *GitHub rejected the token. It may be invalid, expired, or revoked.* | `401`: The token doesn't work | Create a new token, then connect again. |
| *Authorize this token for SAML single sign-on in this organization, then try again.* | The organization enforces SAML single sign-on | Authorize the token for the organization in your token settings. |
| *This token’s 5,000 requests for the hour are used up, so GitHub refuses it until …* | `403` with no requests left. A personal access token gets 5,000 an hour, shared with everything signed in as you, such as GitHub CLI, so the token can be used up before you sign in with it. Its scopes are fine. | Sign in after the time shown. |
| *GitHub asked for fewer requests at once. Wait …, then try again.* | GitHub's secondary rate limit, for example while another console tab signed in as you is busy | Wait the time shown, then try again. |
| *The token is missing permissions: …* | `403` with the permissions the endpoint accepts | Add the listed permission, usually **Agent tasks: Read and write**. |
| *This sign-in can’t change custom properties* on **Customizations** | The token doesn't have the `admin:org` scope, which GitHub requires to change custom properties | Sign out, then use **Login with GitHub**, which asks for it, or a token with `admin:org` (classic) or **Custom properties: Admin** (fine-grained). |
| *This sign-in doesn’t have the admin:org scope GitHub requires to change custom properties.* | `404` on a custom property change. GitHub answers `404` rather than `403` when the scope is missing. | The same as the row above. |
| *GitHub refused the change. Only organization owners, or people granted custom property permissions in the organization, can change custom properties.* | The account isn't allowed to change the organization's custom properties | Ask an organization owner to make the change, or to give you a role that can. |
| A custom property change fails on one repository with *Repository name not found* | The repository was renamed, transferred, or deleted after the list loaded. GitHub refuses the whole request, so the console sends the other repositories again without it. | Nothing for the others. Sign in again to load the current repository list. |
| **Already shows these values.** in a custom property report | The repository already had every value you picked, so no request was sent for it | Nothing. |
| *Not found. This token can’t access the repository, or automations aren’t available in it.* | `404` on an automation endpoint | Give the token access to the repository, and check that automations are enabled there. |
| *GitHub rejected the request: …* | `422`: GitHub refused the configuration | Read GitHub's message. It usually names the field, such as a trigger filter, model, or tool. |
| *Waiting for GitHub’s rate limit* | GitHub asked the console to slow down | Nothing. The run resumes on its own when GitHub allows it. |
| A notice that the organization's model policy can't be read | The token can't read the policy (owners only) | Nothing required. The console uses GitHub's published model list, without graying out disabled models. To gray them out, connect with an organization owner's token that has the permissions above. |
| A notice that GitHub didn't return the organization's model policy, quoting *"Organization model policies are unavailable in enterprise-teams mode"* | The organization's enterprise sets model policy through enterprise teams, and GitHub doesn't return an organization policy for it | Nothing in the console changes that. Every supported model is listed, and GitHub marks one the enterprise hasn't enabled as *"… is unavailable for this automation"*. |
| A model is grayed out under **Disabled by your organization** | The organization's model policy disables it | Choose another model, or ask an organization owner to enable it. |
| `docker run` says port 4173 is already allocated | Another program or container uses that port | Use another host port, such as `-p 127.0.0.1:8080:4173`, then open <http://127.0.0.1:8080>. |
| *Blocked request. This host is not allowed.* | The container was opened by a name other than `localhost` or `127.0.0.1` | Open <http://127.0.0.1:4173> or <http://localhost:4173>. |
| Docker on Windows: *no matching manifest for windows/amd64* | Docker Desktop is set to Windows containers | Choose **Switch to Linux containers** from the Docker Desktop tray icon. |
| Building the image fails to reach `registry.npmjs.org`, or a *blocked by your IT admin* notice appears | A company policy blocks the npm registry | Pull the published image instead, or build through your company's npm mirror as [Container/README.md](https://github.com/jackgkafaty/AgenticAutomationConsole/blob/main/Container/README.md#build-it-yourself) describes. |
| `npm install` fails with `EALLOWREMOTE` | npm 12 refuses tarballs from your registry's storage host | Run `npm install --allow-remote=all` for that install. |
| *Could not reach the app’s local server. Make sure it’s still running (npm run dev).* | The dev or preview server stopped | Start `npm run dev` or `npm run local` again. |
| *GitHub’s automation usage limit is reached for this period…* | `409` on a run | Wait for the period to reset. The batch stops so no more runs fail the same way. |
| A run is **Unconfirmed** | The connection dropped while starting it | Check the automation's tasks on GitHub before running it again. |
| A create is **Unconfirmed** | The connection dropped while creating it, so the console can't tell whether it landed | Check the repository on GitHub. If the automation is there, check its settings, and turn on the Copilot bypass with **Edit** if you wanted it. |
| **Check the bypass lists**, or a bypass row marked **Unconfirmed** | Someone else added an entry to a ruleset's bypass list, or widened one, at the same moment as the console, or the console couldn't confirm its write. Anything they removed or narrowed was already taken back. | Open the ruleset's history in the repository, organization, or enterprise settings, and restore anything that should stay. The row names the ruleset. |
| **Someone else limited it at the same moment**, after saving an edit | Someone else took something away from the automation, or narrowed it, as you saved, and your save undid that | Nothing. Their change was made again. If the result lists any that couldn't be made again, make them on GitHub. |
| **Couldn’t confirm the save** | The connection dropped while saving an edit, so the console can't tell whether it landed | Check the automation on GitHub. Saving again is safe, because changes already in place aren't sent twice. |
| A repository can't be selected | It isn't eligible: archived, disabled, public, or no write access | Its row shows the reason. Fix the repository, or leave it out. |
| *Branch protection: N of M* in the tab bar after signing in | GitHub's repository list doesn't include branch protection, so the console checks every repository once in the background. It doesn't load the repository list again. | Nothing. Filters and exports use the results as they arrive. Signing in again in the same tab revalidates them with requests that don't count against the hourly limit. |
| *Branch protection: N of M · waiting* | The console is finding your automations by checking each repository, so the background check waits and they load as fast as GitHub allows. | Nothing. The check resumes once they've loaded, and repositories you open, select, or export are still checked. |
| *Branch protection: N of M · paused until 9:48 PM (hourly limit)* | Fewer than 250 of the token's GitHub requests for the hour are left, so the background check reserves them for what you do. A personal access token gets 5,000 an hour, shared with everything signed in as you, such as GitHub CLI, so other tools can bring the pause sooner. Hover over it for the numbers. | Nothing. The check resumes on its own when the hour resets, and repositories you open or select are still checked. |
| *paused until … (hourly limit used up)* or *(GitHub asked to slow down)* after the branch protection count | GitHub refused requests because the hour's requests are used up, or too many arrived at once, for example from another console tab signed in as you | Nothing. Checks resume on their own at the time shown. Close other console tabs if it keeps happening. |
| A Chrome DevTools issue: *Content Security Policy of your site blocks the use of eval* | Something injected into the page, usually a browser extension, tried to run `eval`. The console never uses it, and its Content Security Policy blocks it. | Nothing. Check the issue's source location, which points to the extension. |
| *Copilot doesn’t accept classic personal access tokens.* | **Improve prompt** needs a token Copilot accepts | Sign in with the token `gh auth token` prints, or a fine-grained token owned by your account with the **Copilot Requests** permission. |
| *Copilot couldn’t sign in with this token.* or *This token can’t use Copilot.* | GitHub refused the token for Copilot because it's invalid, owned by an organization, missing **Copilot Requests**, or its account has no Copilot access | Same as above. The message includes GitHub's reason. |
| *Couldn’t read this run’s activity* with *This token can’t read this run’s log* | GitHub's Copilot API refused the token for agent sessions | Sign in with the token `gh auth token` prints. The run's state and **Open on GitHub** still work. |
| *GitHub is creating this run* on a run page | GitHub creates a run's task in the background after **Run** | Nothing. It appears within moments, and the page waits up to 3 minutes. |
| *Showing the first 64 KB* in a step | The step's output is longer | Choose **See all of it on GitHub**. |
| *This organization hasn’t approved the console’s GitHub sign-in.* | The organization restricts third-party OAuth Apps | Ask an organization owner to approve **Agentic Automation Console** under **Third-party access** in the organization's settings, or sign in with a token. |
| *The code expired* | Codes from GitHub work for 15 minutes | Choose **Get a new code**. |
| *Sign-in was canceled* | Authorization was declined on GitHub's page | Choose **Try again**. |
| *GitHub doesn’t recognize the console’s OAuth App* | `AAC_GITHUB_CLIENT_ID` isn't the Client ID of an OAuth App | Check the ID on the OAuth App's settings page. |
| *The console’s OAuth App doesn’t allow device sign-in* | The OAuth App doesn't have device flow on | Check **Enable Device Flow** in the OAuth App's settings. |
| *Your GitHub login expired. Log in again.* | GitHub refused to renew the token, for example because the console's authorization was revoked in your GitHub settings | Sign in again. |
| You're signed out after a refresh | The console never saves tokens | Sign in again. |
