## What you need

- **Docker** to run the published image, or **Node.js 22.12 or later** to run the app and its local server from source.
- **A current browser**, such as Chrome, Edge, Safari, or Firefox.
- **A GitHub account** with write access to the target repositories, to log in with GitHub, or a token for one, as described next.
- Repositories that are private or internal, with Copilot cloud agent and automations enabled.

## Create a token

Only needed to log in with a token. **Login with GitHub** needs none.

### Fine-grained personal access token (recommended)

1. In GitHub, open **Settings → Developer settings → Personal access tokens → Fine-grained tokens**, then choose **Generate new token**.
2. Set **Resource owner** to the organization.
3. Under **Repository access**, choose the repositories you'll manage, or **All repositories**.
4. Under **Repository permissions**, set **Agent tasks** to **Read and write**. **Metadata: Read** is included automatically. For the **Branch protection** column, also set **Contents** to **Read-only**. To let Copilot bypass rulesets while deploying, set **Administration** to **Read and write**.
5. Generate the token and copy it.

### Classic personal access token

Grant the `repo` scope.

### For Improve prompt with GitHub Copilot

Improving a prompt asks GitHub Copilot with your token and consumes AI credits from your Copilot plan, so the token needs Copilot access. Copilot accepts an OAuth token, such as the one `gh auth token` prints, or a fine-grained token owned by **your account** (not the organization) with the **Copilot Requests** account permission. It doesn't accept classic personal access tokens. A fine-grained token can have only one owner, and the console's token is usually owned by the organization, so the simplest way to use both is to sign in with the token `gh auth token` prints. [Authenticating GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli)

### Optional: the organization's model policy

With your organization's Copilot model policy, read once when the organization loads, the model picker offers only the models it enables, named exactly as the policy names them, and grays out the ones it disables. Only organization owners can read that policy: a fine-grained token needs the **Administration** organization permission (read and write), and a classic token needs the `admin:org` or `repo` scope. When GitHub doesn't return it, the picker lists every model Copilot cloud agent supports, and a notice quotes GitHub's answer. [API reference](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/API-reference#token-permissions-per-endpoint) lists the permission for every endpoint.

> [!IMPORTANT]
> If the organization uses SAML single sign-on, authorize the token for it after you create it.

## Run the app

### With Docker

The published image holds the app as is, so no Node.js or npm is needed. It runs on Windows (Docker Desktop with Linux containers, its default), macOS (Intel and Apple silicon), and Linux.

1. Pull the image:

   ```sh
   docker pull ghcr.io/jackgkafaty/agentic-automation-console:latest
   ```

2. Start it:

   ```sh
   docker run --rm -p 127.0.0.1:4173:4173 ghcr.io/jackgkafaty/agentic-automation-console:latest
   ```

3. Open <http://127.0.0.1:4173>. Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop it.

To run it in the background, use `docker run -d --name agentic-automation-console -p 127.0.0.1:4173:4173 ghcr.io/jackgkafaty/agentic-automation-console:latest`, then `docker stop agentic-automation-console` and `docker start agentic-automation-console`. To use another port, change only the first number, for example `-p 127.0.0.1:8080:4173`. To update, pull the image again and start a new container. [Container/README.md](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/Container/README.md) has the details, including building the image yourself.

Keep `127.0.0.1` in `-p`: it keeps the app reachable only from your own computer, as it is outside a container.

### From source

```sh
npm install
npm run dev     # development, with hot reload, at http://127.0.0.1:5173
```

Or run the production build, which can be installed as an app:

```sh
npm run local   # builds, then serves at http://127.0.0.1:4173
```

Or serve the build with the same production server the container uses (Node.js 22.18 or later):

```sh
npm run prod    # builds, then serves at http://127.0.0.1:4173
```

### Set up Login with GitHub

Login with GitHub uses the console's own OAuth App, built in, so there's nothing to set up. To use one your organization registers instead, for example to manage its approval under the organization's third-party access settings:

1. Register an OAuth App in the organization's or your settings, under **Developer settings → OAuth Apps → New OAuth App**. Any homepage works. The form requires a callback URL, such as `http://127.0.0.1:4173`, though login doesn't use it.
2. Check **Enable Device Flow**, then register it. Don't generate a client secret: the device flow doesn't need one. **Expire user access tokens** can stay on; the console renews them.
3. Start the console with `AAC_GITHUB_CLIENT_ID` set to the app's Client ID: `docker run -e AAC_GITHUB_CLIENT_ID=<client ID> …`, or `AAC_GITHUB_CLIENT_ID=<client ID> npm run dev`.

A console with no client ID shows these steps when you choose **Login with GitHub**.

To install it, open <http://127.0.0.1:4173>, then choose **Install app** in the header (Chrome or Edge) or **File → Add to Dock** (Safari). The installed app has shortcuts for Create, Edit, and Delete. It still needs `npm run local`, `npm run prod`, or the container running to reach GitHub.

## Log in

### Login with GitHub

1. Choose **Login with GitHub**. The console gets a code from GitHub and shows it.
2. Choose **Copy code and open GitHub**. GitHub's device page opens with the code copied: paste it, then choose **Authorize Agentic Automation Console**. The console notices on its own within a few seconds; there's nothing to copy back.
3. Choose one of your organizations, or enter another by name or github.com address. The console checks it, then opens **Overview**.

Login asks for the `repo` and `read:org` scopes, as a classic token with `repo` would have. The token GitHub issues lasts eight hours; the console renews it in the background before then. An organization that restricts third-party apps has to approve the console once: an organization owner approves **Agentic Automation Console** under **Third-party access** in the organization's settings.

### Login with a token

1. Choose **Login with a token**.
2. Enter the organization name, or paste its github.com address, then choose **Continue**.
3. Paste the token, then choose **Connect**. The app checks the token against GitHub, then opens **Overview**. The tab bar shows repositories loading in the background.

Either way, the token stays in the page's memory only. Refreshing the page or choosing **Sign out** clears it. To work in another organization, choose **Switch organization** in the account menu: it goes back to choosing one, without logging in again.

## Deploy one automation to many repositories

1. On **View automations**, choose **New automation** (or **Create automation** on **Overview**).
2. **Configure.** Fill in the form:
   - **Name and type.** Give the automation a name and choose its type. **Shared** is visible to everyone with access to the repository and runs as Copilot. **Personal** is yours alone and runs as you.
   - **Triggers.** Use **Choose a trigger**, then point at a kind of event (Issues, Pull requests, Security, Automations) and pick one from its submenu, or pick **Schedule**. Set what its tools can change and whether Copilot activity counts, and open **More options** for filters.
   - **Prompt.** Describe what the agent should do, in Markdown if you like: the box styles it as you type, the way GitHub renders it. GitHub's shortcuts work, such as ⌘B for bold and ⌘K for a link. Pick the model and reasoning effort along the bottom of the prompt box, or leave the model on **Copilot Fusion** to let GitHub choose. Hover over a model to see what it costs per 1M tokens and its max context. To tighten the prompt, select the Copilot head at the right of the prompt box, then **Improve prompt**: Copilot rewrites it for the cloud agent and suggests the permissions it needs, you review both, and **Replace prompt** puts it in the box, where you can still edit it. What Copilot suggests is listed under **Suggested permissions**, checked, each with its reason: tools, and **Change anything in this repository** when an event-triggered run has to change more than the item that started it, such as merging into `main`. Uncheck any you don't want, and the button reads **Replace prompt and add *N* permissions**. Nothing you've already selected is removed. Each improvement consumes AI credits.
   - **Permissions.** Choose tools, who can start event-triggered runs, and whether continuous history is on. Each tool group has a **Select all** at the right of its heading (**Clear** once they're all selected).

   Choose **Choose repositories**. Any problems are highlighted, and the page scrolls to the first one.
3. **Repositories.** Search, filter, and tick repositories, 50 per page. To target only protected repositories, set **Branch protection** to **Yes** next to the search box. To deploy everywhere, choose **Select all *N* eligible**, then **Continue**.
4. **Review.** The plan marks each repository **Will create**, **Already exists**, or **Blocked**:
   - To include shared automations other people created, choose **Check every repository now**.
   - Expand **Prompt** or **API request** to see exactly what will be sent.
   - **Branch protection** shows whether the selected repositories have it. Choose **Recheck** to ask GitHub again for just those repositories, for example after adding a ruleset. If any have branch protection, turn on **Add Copilot cloud agent to the bypass list** so Copilot can push its branches there. Tick **Also change organization rulesets** or **Also change enterprise rulesets** only if you mean to exempt Copilot everywhere those rulesets apply.
5. **Deploy.** Watch the progress bar and results ledger fill in.
   - **Pause** stops after the current repository. **Stop** ends the run.
   - If GitHub rejects the configuration, the run pauses so you can **Stop** or **Continue with the rest**.
   - Choose **Download report (CSV)** when the run ends.
   - Back on the list, the automations you just created are already there; the rest of the list isn't loaded again.
   - **Large runs.** Each repository takes about 6 of the 900 points a minute GitHub allows (a check before the write, then the write), so the app creates about 120 a minute: about 35 minutes for 4,000 repositories. GitHub also limits how much content an account creates, in general to about 80 requests a minute and 500 an hour. If it applies that limit to automations, the run waits each time and takes hours instead, but no repository fails because of it. Keep the tab open, because the token lives only in it, and visible, because browsers slow down background tabs. The app keeps the screen awake while it runs.

## Work with automations

Open **Agent Automation**, or choose **View automations** on Overview. The list shows the agent automations GitHub returns for the organization: everything you created. With thousands, GitHub takes about 2 minutes for each batch, so meanwhile the console checks repositories directly, several at once, and yours start showing within seconds. A progress bar above the list shows how many of yours have been found, how many repositories have been checked, and, once every repository is listed, about how long is left at the current pace, and the count in the tab bar grows; you can filter and act on those already listed. While they load, a search covers the ones found so far, and the list's header says so, such as *6 of 52 automations match so far*; repositories whose names match your search are checked first, so the results fill in within seconds, and the progress bar says when all of them have been checked. If GitHub's list fails, every repository is checked instead, so the list still completes, in about five and a half minutes for 4,000 repositories. To include shared automations other people created, choose **Check every repository**; its progress also shows in the tab bar. Filter by name or type to find what you need. To see how runs went, or pick up a change made elsewhere, without reloading everything, choose **Refresh status**: it checks the automations on the current page again. **Reload list** loads the list again as it's shown: your automations, or, after **Check every repository**, every repository again. The list stays in view while each repository is checked again, and **Stop checking** puts it back as it was.

### Edit one

1. Choose **Edit** on its row, or its name.
2. Change what you need, then choose **Review changes**.
3. Check the before-and-after table, then choose **Save changes**. Only the changed fields are sent.
   - If the repository has rulesets, **Copilot cloud agent on the bypass list** shows whether the agent is already on them. Switch it on to add the agent, or off to remove it; the change applies when you save. With no other changes, the button reads **Add to the bypass list** or **Remove from the bypass list**.

### Run some

1. Choose **Run** on a row, or tick rows and choose **Run** in the list header.
2. Check the list, which groups the selection by name. Optionally add **Context** for this run only.
3. Choose **Run *N* automations**, then watch each one start. Each result shows the task ID GitHub returned, and once every run has started, **View run** follows it.

### Follow a run

1. Choose **View run** on a row. An automation with a run going shows **Running** next to its name.
2. Watch the timeline. New steps appear every few seconds, and the page follows them. Scroll up to read, then choose **Jump to latest** to follow again.
3. Open a step to see its output. Choose another run in the **Run** picker, or **Open on GitHub** for the run's page there.

### Delete some

1. Choose **Delete** on a row, or tick rows and choose **Delete** in the list header. To remove one automation from many repositories, filter by its name, then choose **Select all *N* matching**.
2. Check the list, which groups the selection by name. Type the organization name, then choose **Delete *N* automations**.
3. Watch the progress, then choose **Download report (CSV)** or **Back to automations**.

## Export the repository list

1. Open **Agent Automation**, then **Repositories** in the sidebar.
2. Narrow the list if you like: search, choose **All**, **Eligible**, or **Not eligible**, and set **Branch protection** to **Yes** or **No**.
3. Choose **Export CSV**, above the list on the right. Every repository the filters show is exported, on every page. Branch protection comes from the check that starts when you sign in; if it's still running, the file downloads as soon as it finishes, or choose **Cancel**.

## Reports

Create, Run, and Delete each produce a CSV report with these columns:

| Column | Contents |
| --- | --- |
| Automation | Run and Delete: the automation's name |
| Repository | `owner/name` |
| Result | **Succeeded**, **Skipped**, **Failed**, or **Uncertain**. Create also lists repositories it didn't attempt, with the reason, such as *Not deployed: Already exists*. |
| Details | What happened, in plain language |
| Automation ID | The created, existing, or deleted automation's ID. Run reports a **Task ID** instead. |

The **Repositories** export (`repositories-<organization>-<date>.csv`) has these columns:

| Column | Contents |
| --- | --- |
| Repository | `owner/name` |
| Description | The repository's description |
| Visibility | **Public**, **Private**, or **Internal** |
| Your access | Your role in the repository, as in the table |
| Last push | The time of the last push, in UTC (ISO 8601) |
| Branch protection | **Yes**, **No**, or **Unknown** when the token can't read the repository's branches |
| Eligibility | **Eligible**, or why the repository can't hold automations |
| URL | The repository's address on GitHub |

## Troubleshooting

| You see | What it means | What to do |
| --- | --- | --- |
| **Checked all N eligible repositories** | Every eligible repository was checked directly, which finds every automation of yours the console can change, whether or not GitHub's own list of them came through; with thousands, that list can fail with a `504`. | Nothing: the list is complete. Repositories that aren't eligible (public, archived, disabled, or read-only for you) aren't checked, and the message says how many. |
| **N repositories couldn't be checked**, or **Checking stopped early** | A repository's check failed, even on a second try at the end, or checking stopped, such as when GitHub rejects the token | **Reload list** to try again. The message names the first repository and why, since automations there may be missing. |
| *Stopped after N automations*, or *Couldn’t load your automations* | GitHub refused a page of your automations, or took more than five minutes for one | **Try again**. What was already listed stays until then. |
| *This GitHub API route is not available through the app’s local server* | A page left open while the console was updated asked for something the new version reads another way | Reload the page and log in again. |
| *GitHub rejected the token. It may be invalid, expired, or revoked.* | `401`: the token doesn't work | Create a new token, then connect again. |
| *Authorize this token for SAML single sign-on in this organization, then try again.* | The organization enforces SAML SSO | Authorize the token for the organization in your token settings. |
| *This token’s 5,000 requests for the hour are used up, so GitHub refuses it until …* | `403` with no requests left. A personal access token gets 5,000 an hour, and everything signed in as you, such as GitHub CLI, draws on the same limit, so the token can be used up before you sign in with it. Its scopes are fine. | Sign in after the time shown. |
| *GitHub asked for fewer requests at once. Wait …, then try again.* | GitHub’s secondary rate limit, for example while another console tab signed in as you is busy | Wait the time shown, then try again. |
| *The token is missing permissions: …* | `403` with the permissions the endpoint accepts | Add the listed permission, usually **Agent tasks: Read and write**. |
| *Not found. This token can’t access the repository, or automations aren’t available in it.* | `404` on an automation endpoint | Give the token access to the repository, and check that automations are enabled there. |
| *GitHub rejected the request: …* | `422`: GitHub refused the configuration | Read GitHub's message. It usually names the field, such as a trigger filter, model, or tool. |
| *Waiting for GitHub’s rate limit* | GitHub asked the app to slow down | Nothing. The run resumes on its own when GitHub allows it. |
| A notice that the organization's model policy can't be read | The token can't read the policy (owners only) | Nothing required. The app uses GitHub's published model list, without graying out disabled models. To gray them out, connect with an organization owner's token that has the permissions above. |
| A notice that GitHub didn't return the organization's model policy, quoting *"Organization model policies are unavailable in enterprise-teams mode"* | The organization's enterprise sets model policy through enterprise teams, and GitHub doesn't return an organization policy for it | Nothing in the app changes that. Every supported model is listed; GitHub marks one the enterprise hasn't enabled as *"… is unavailable for this automation"*. |
| `docker run` says port 4173 is already allocated | Another app or container uses that port | Use another host port, such as `-p 127.0.0.1:8080:4173`, then open <http://127.0.0.1:8080>. |
| *Blocked request. This host is not allowed.* | The container was opened by a name other than `localhost` or `127.0.0.1` | Open <http://127.0.0.1:4173> or <http://localhost:4173>. |
| Docker on Windows: *no matching manifest for windows/amd64* | Docker Desktop is set to Windows containers | Choose **Switch to Linux containers** from the Docker Desktop tray icon. |
| Building the image fails to reach `registry.npmjs.org`, or a *blocked by your IT admin* notice appears | A company policy blocks the npm registry | Pull the published image instead, or build through your company's npm mirror as [Container/README.md](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/Container/README.md#build-it-yourself) describes. |
| A model is grayed out under **Disabled by your organization** | The organization's model policy disables it | Choose another model, or ask an organization owner to enable it. |
| The list is missing an automation you expect | It's a shared automation someone else created | Choose **Check every repository**. |
| *GitHub’s automation usage limit is reached for this period…* | `409` on a run | Wait for the period to reset. The batch stops so no more runs fail the same way. |
| A run is **Unconfirmed** | The connection dropped while starting it | Check the automation's tasks on GitHub before running it again. |
| A create is **Unconfirmed** | The connection dropped while creating it, so whether it landed can't be told | Check the repository on GitHub. If the automation is there, check its settings, and turn on the Copilot bypass with Edit if you wanted it. |
| **Check the bypass lists**, or a bypass row marked **Unconfirmed** | Someone else added an entry to a ruleset's bypass list, or widened one, at the same moment as the app, or the app couldn't confirm its write. Anything they removed or narrowed was already taken back. | Open the ruleset's history in the repository, organization, or enterprise settings, and restore anything that should stay. The row names it. |
| **Someone else limited it at the same moment**, after saving an edit | Someone else took something away from the automation, or narrowed it, as you saved, and your save had undone that | Nothing: it was made again. If the result lists some that couldn't be, make them again on GitHub. |
| **Couldn’t confirm the save** | The connection dropped while saving an edit, so whether it landed isn't known | Check the automation on GitHub. Saving again is safe: changes already in place aren't sent twice. |
| A repository can't be selected | It isn't eligible: archived, disabled, public, or no write access | The reason is shown on its row. Fix the repository, or leave it out. |
| *Could not reach the app’s local server. Make sure it’s still running (npm run dev).* | The dev or preview server stopped | Start `npm run dev` or `npm run local` again. |
| *Branch protection: N of M* in the tab bar after signing in | GitHub's repository list doesn't include branch protection, so every repository is checked once in the background. The repository list itself isn't loaded again. | Nothing. Filters and exports use the answers as they arrive. Signing in again in the same tab revalidates them with requests that don't count against the hourly limit. |
| *Branch protection: N of M · waiting* | Your automations are being found by checking each repository, so the background check gives way and they load as fast as GitHub allows. | Nothing. It carries on once they've loaded, and repositories you open, select, or export are still checked. |
| *Branch protection: N of M · paused until 9:48 PM (hourly limit)* | Fewer than 250 of the token’s GitHub requests for the hour are left, so the background check keeps them for what you do. A personal access token gets 5,000 an hour, shared with everything signed in as you, such as GitHub CLI, so other tools can bring the pause sooner. Hover over it for the numbers. | Nothing. It goes on by itself when the hour resets, and repositories you open or select are still checked. |
| *paused until … (hourly limit used up)* or *(GitHub asked to slow down)* after the branch protection count | GitHub refused requests: the hour’s requests are used up, or too many arrived at once, for example from another console tab signed in as you | Nothing. Checks go on by themselves at the time shown. Close other console tabs if it keeps happening. |
| A Chrome DevTools issue: *Content Security Policy of your site blocks the use of eval* | Something injected into the page, usually a browser extension, tried to run `eval`. The app never uses it, and its policy blocks it. | Nothing. Check the issue's source location: it points to the extension. |
| *Copilot doesn’t accept classic personal access tokens.* | Improve prompt needs a token Copilot accepts | Sign in with the token `gh auth token` prints, or a fine-grained token owned by your account with the **Copilot Requests** permission. |
| *Copilot couldn’t sign in with this token.* or *This token can’t use Copilot.* | GitHub refused the token for Copilot: it's invalid, owned by an organization, missing **Copilot Requests**, or its account has no Copilot access | Same as above. The message includes GitHub's reason. |
| *Couldn’t read this run’s activity* with *This token can’t read this run’s log* | GitHub's Copilot API refused the token for agent sessions | Sign in with the token `gh auth token` prints. The run's state and **Open on GitHub** still work. |
| *GitHub is creating this run* on a run page | GitHub creates a run's task in the background after **Run** | Nothing. It appears within moments; the page waits up to 3 minutes. |
| *Showing the first 64 KB* in a step | The step's output is longer | Choose **See all of it on GitHub**. |
| *This organization hasn’t approved the console’s GitHub sign-in.* | The organization restricts third-party OAuth Apps | Ask an organization owner to approve **Agentic Automation Console** under **Third-party access** in the organization's settings, or log in with a token. |
| *The code expired* | Codes from GitHub work for 15 minutes | Choose **Get a new code**. |
| *Sign-in was canceled* | Authorization was declined on GitHub's page | Choose **Try again**. |
| *GitHub doesn’t recognize the console’s OAuth App* | `AAC_GITHUB_CLIENT_ID` isn't the Client ID of an OAuth App | Check the ID on the app's settings page. |
| *The console’s OAuth App doesn’t allow device sign-in* | The OAuth App doesn't have device flow on | Check **Enable Device Flow** in the app's settings. |
| *Your GitHub login expired. Log in again.* | GitHub refused to renew the token, for example because the console's authorization was revoked in your GitHub settings | Log in again. |
| You're signed out after a refresh | Tokens are never saved | Log in again. |
| `npm install` fails with `EALLOWREMOTE` | npm 12 refuses tarballs from your registry's storage host | Run `npm install --allow-remote=all` for that install. |
