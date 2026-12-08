The app talks to the [GitHub REST API](https://docs.github.com/en/enterprise-cloud@latest/rest?apiVersion=2026-03-10), and it pins [API version](https://docs.github.com/en/enterprise-cloud@latest/rest/about-the-rest-api/api-versions?apiVersion=2026-03-10) `2026-03-10` on every request. Requests go from the browser to the app's local server, which forwards an allowlist of routes to `https://api.github.com`. [Architecture](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Architecture) explains why. Login with GitHub uses GitHub's device flow instead (see [Login with GitHub](#login-with-github)), and two features use Copilot: prompt improvement, which asks GitHub Copilot through the Copilot SDK (see [Copilot, for improving prompts](#copilot-for-improving-prompts)), and the run page, which reads a run's activity from the Copilot API (see [Copilot API, for following runs](#copilot-api-for-following-runs)).

> [!NOTE]
> The agent automation endpoints are in public preview and subject to change.

## Endpoints the app uses

| # | Method | Endpoint | Purpose in the app | Used in | GitHub documentation |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET` | `/user` | Confirms the token works and identifies who is signed in. For classic tokens, the `X-OAuth-Scopes` response header shows which scopes the token has. | Connect | [Get the authenticated user](https://docs.github.com/en/enterprise-cloud@latest/rest/users/users?apiVersion=2026-03-10#get-the-authenticated-user) |
| 2 | `GET` | `/orgs/{org}` | Confirms the organization exists and the token can see it, and supplies the name and avatar in the header. | Connect | [Get an organization](https://docs.github.com/en/enterprise-cloud@latest/rest/orgs/orgs?apiVersion=2026-03-10#get-an-organization) |
| 3 | `GET` | `/orgs/{org}/repos` | Loads every repository in the organization: 100 per page, with pages fetched 4 at a time as [background reads](#how-requests-are-made). Each repository's visibility, archived state, and your permissions decide whether it can host an automation. | Right after connecting. The list feeds the Create repository picker, eligibility, and full checks. | [List organization repositories](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/repos?apiVersion=2026-03-10#list-organization-repositories) |
| 4 | `GET` | `/orgs/{org}/copilot/model-policies` | Read once, when the organization loads. The model picker offers only the cloud agent models the policy enables, and lists the ones it disables grayed out (unconfigured models, and models that follow a disabled default availability, count as disabled). It sends each model's name exactly as the policy gives it. Choosing a disabled model is blocked. When GitHub doesn't return the policy, such as `404` for an organization whose enterprise sets model policy through enterprise teams, every supported model is listed and a notice quotes GitHub's answer. | Create and Edit (Model section) | [Get model policies for an organization](https://docs.github.com/en/enterprise-cloud@latest/rest/copilot/copilot-model-policy-management?apiVersion=2026-03-10#get-model-policies-for-an-organization) |
| 5 | `GET` | `/agents/automations` | Lists every automation **you created** across all repositories, personal and shared. With thousands, GitHub takes close to two minutes a page however few it holds, and doesn't say how many pages there are, so the local server reads 16 pages at once and streams each to the browser as it arrives (see [Listing your automations](#listing-your-automations)). This list powers the automations list, the Overview summary, and the Create quick check, which reuses it once it has loaded. | Overview, View automations, Create (review) | [List automations for user](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-automations-for-user) |
| 6 | `GET` | `/agents/repos/{owner}/{repo}/automations` | Lists one repository's automations: every shared automation, including other people's, plus your personal ones. It serves five uses:<br>• Optional full checks.<br>• The re-check right before each create.<br>• Settling a create the network left uncertain.<br>• Fallback searches.<br>• ID suggestions for the "Other automations" triggers. | View automations, Create, Edit | [List automations for a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-automations-for-a-repository) |
| 7 | `POST` | `/agents/repos/{owner}/{repo}/automations` | Creates the configured automation in each selected repository. | Create (deploy) | [Create an automation for a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#create-an-automation-for-a-repository) |
| 8 | `GET` | `/agents/repos/{owner}/{repo}/automations/available-triggers` | Lists the triggers GitHub supports for a repository, with each trigger's filter fields. The app builds the trigger picker and its fields from this response. | Create and Edit (Triggers section) | [List available automation triggers for a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-available-automation-triggers-for-a-repository) |
| 9 | `GET` | `/agents/repos/{owner}/{repo}/automations/available-tools` | Lists the tool groups and MCP servers an automation can use in a repository. The app builds the tool picker from this response, and Improve prompt sends the same list to Copilot. | Create and Edit (Permissions section, Improve prompt) | [List available automation tools for a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-available-automation-tools-for-a-repository) |
| 10 | `GET` | `/agents/repos/{owner}/{repo}/automations/{automation_id}` | Loads an automation's full configuration, including its prompt, so you can edit it. Delete also uses it to confirm an automation still has the name and type it had when you selected it, and to settle a deletion the network left uncertain. | Edit, Delete | [Get an automation](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#get-an-automation) |
| 11 | `PATCH` | `/agents/repos/{owner}/{repo}/automations/{automation_id}` | Saves an edit: only the fields you changed, made to the automation as #10 read it right before, so changes someone else saved meanwhile stay. Triggers and tools, which GitHub replaces whole, are sent with only your changes made to them. A second `PATCH` makes again anything someone else took away or narrowed at the very same moment. | Edit (save) | [Update an automation](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#update-an-automation) |
| 12 | `DELETE` | `/agents/repos/{owner}/{repo}/automations/{automation_id}` | Deletes each selected automation. | Delete (run) | [Delete an automation](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#delete-an-automation) |
| 13 | `POST` | `/agents/repos/{owner}/{repo}/automations/{automation_id}/tasks` | Starts each selected automation once, with `event: manual` and optional context of up to 10,000 characters. GitHub answers `202` with a task ID and creates the task in the background. | Run | [Run an automation](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#run-an-automation) |
| 14 | `GET` | `/repos/{owner}/{repo}/branches?protected=true&per_page=1` | Fills the **Branch protection** column: **Yes** when any branch is protected by a classic branch protection rule or a ruleset. One call per repository, four at a time as [background reads](#how-requests-are-made), within the app's 12 requests a second. Rows on screen, the repositories selected in Create, and **Recheck** go first; the background check waits while fewer than 250 requests of the hourly quota are left, and gives way while your automations are found by checking each repository (#6), though rows on screen, selected repositories, and exports still go. Answers are remembered for the session. Signing in again in the same tab sends `If-None-Match` with the earlier ETag, so unchanged answers come back as `304` and don't count against the hourly rate limit. | Repositories, Create (repositories and review) | [List branches](https://docs.github.com/en/enterprise-cloud@latest/rest/branches/branches?apiVersion=2026-03-10#list-branches) |
| 15 | `GET` | `/repos/{owner}/{repo}/rulesets?includes_parents=true&targets=branch` | Lists every branch ruleset that applies to the repository: its own, and the organization's and enterprise's, with where each comes from. | Create (deploy) and Edit, with the Copilot cloud agent bypass | [Get all repository rulesets](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/rules?apiVersion=2026-03-10#get-all-repository-rulesets) |
| 16 | `GET` | `/repos/{owner}/{repo}/rulesets/{ruleset_id}` | Reads a repository ruleset's bypass list, to see whether Copilot cloud agent is on it and to change it. GitHub returns the list only to callers with write access to the ruleset, and the app never changes a ruleset whose list it couldn't read. | Create (deploy) and Edit, with the Copilot cloud agent bypass | [Get a repository ruleset](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/rules?apiVersion=2026-03-10#get-a-repository-ruleset) |
| 17 | `PUT` | `/repos/{owner}/{repo}/rulesets/{ruleset_id}` | Sends only `bypass_actors`: the list it read with Copilot cloud agent added (`Integration`, app ID 1143301, `always`) or, in Edit, removed. The rest of the ruleset stays as it is. If someone else removed an entry, or narrowed its bypass mode, at the same moment, the list is written again with only those entries removed or narrowed again, never adding or widening one. | Create (deploy) and Edit (save), with the Copilot cloud agent bypass | [Update a repository ruleset](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/rules?apiVersion=2026-03-10#update-a-repository-ruleset) |
| 18 | `GET`, `PUT` | `/orgs/{org}/rulesets/{ruleset_id}` | The same for an organization ruleset, once per deploy however many repositories it covers. Only when **Also change organization rulesets** is ticked. | Create (deploy, with the Copilot bypass on) | [Organization rulesets](https://docs.github.com/en/enterprise-cloud@latest/rest/orgs/rules?apiVersion=2026-03-10) |
| 19 | `GET`, `PUT` | `/enterprises/{enterprise}/rulesets/{ruleset_id}` | The same for an enterprise ruleset, once per run. Only when **Also change enterprise rulesets** is ticked. | Create (deploy) and Edit (save), with the Copilot bypass on | [Enterprise rulesets](https://docs.github.com/en/enterprise-cloud@latest/rest/enterprise-admin/rules?apiVersion=2026-03-10) |
| 20 | `GET` | `/repos/{owner}/{repo}/rulesets/{ruleset_id}/history?per_page=100`, `/orgs/{org}/rulesets/{ruleset_id}/history`, `/enterprises/{enterprise}/rulesets/{ruleset_id}/history` | Reads the ruleset's newest versions right before each bypass list write, then twice after it, a second apart. The app's own version is by you, stamped within moments of the write, holds exactly the list written, and stays the newest on both reads. A version saved between the one the app read and its own came from someone else at the same moment and was undone by the app's write: what it removed or narrowed is taken back at once (#17), and anything it added or widened is reported for review. If the history can't be read first, the bypass list isn't changed. | Create (deploy) and Edit (save), with the Copilot cloud agent bypass | [Get repository ruleset history](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/rules?apiVersion=2026-03-10#get-repository-ruleset-history) |
| 21 | `GET` | `…/rulesets/{ruleset_id}/history/{version_id}` (repository, organization, or enterprise) | Reads the bypass list of versions around the write: yours from those moments, to find the app's own, and the one its write replaced, to find what it undid. When the app's own version can't be found, it reads every version since the one it read, and takes back whatever any of them removed or narrowed. | Create (deploy) and Edit (save), with the Copilot cloud agent bypass | [Get repository ruleset version](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/rules?apiVersion=2026-03-10#get-repository-ruleset-version) |
| 22 | `GET` | `/agents/repos/{owner}/{repo}/automations/{automation_id}/revisions?per_page=100` | Reads the automation's newest revisions after saving an edit, up to three times a second apart. The save's own revision and the version it started from are found by the exact times GitHub stamped them, and any change someone else saved in between is checked: whatever it took away or narrowed is made again (#10, #11), and its other changes are reported with the fields the save replaced. When the save's own revision can't be found, every revision since the read counts. | Edit (save) | [List revisions for an automation](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-revisions-for-an-automation) |
| 23 | `GET` | `/agents/repos/{owner}/{repo}/automations/{automation_id}/tasks?per_page=10` | Lists an automation's recent runs. GitHub orders them by when they last changed, which a run in progress doesn't, so the app reads the newest 10 and shows a run still going, or else the newest: **Running** and **View run** on each row of the list's current page, checked again every 20 seconds while a run is going. The run page lists 20, newest first, in its run picker. | View automations, run page | [List tasks for an automation in a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-tasks-for-an-automation-in-a-repository) |
| 24 | `GET` | `/agents/repos/{owner}/{repo}/tasks/{task_id}` | Reads one run: its state, branch, page on github.com, and sessions, with each session's model, the AI credits it has used, and its error. Read every 10 seconds while the run is going. Right after **Run**, GitHub may not have created the task yet, so a `404` is tried again every few seconds for up to 3 minutes. | Run page | [Get a task by repo](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-tasks/agent-tasks?apiVersion=2026-03-10#get-a-task-by-repo) |
| 25 | `GET` | `/user/orgs?per_page=100` | Lists the organizations the signed-in account belongs to, to choose one after logging in with GitHub or when switching organizations. | Log in, Switch organization | [List organizations for the authenticated user](https://docs.github.com/en/enterprise-cloud@latest/rest/orgs/orgs?apiVersion=2026-03-10#list-organizations-for-the-authenticated-user) |

All of these routes but #5, and nothing else, are on the local server's allowlist in [`server/githubProxy.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/githubProxy.ts). The typed functions that call them live in [`src/api/github.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/api/github.ts). The local server reads #5 itself, below.

## Copilot, for improving prompts

One feature asks GitHub Copilot instead of calling the REST API: **Improve prompt with GitHub Copilot** in the Create and Edit forms. The browser posts the prompt to the local server at `POST /api/copilot/improve-prompt`, with the same token and checks as every other request ([`server/copilotPrompt.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/copilotPrompt.ts)). The local server asks Copilot through the [Copilot SDK](https://github.com/microsoft/copilot-sdk) (`@microsoft/copilot-sdk`), which runs the Copilot runtime, the engine behind Copilot CLI, on your computer or in the container. [Architecture](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Architecture#prompt-improvement-with-copilot) describes how each improvement is isolated.

| | |
| --- | --- |
| Request | `{ "prompt": "…", "name": "…", "tools": [{ "id": "github/search_pull_requests", "title": "…", "group": "…", "description": "…", "scope": "read", "enabled": false }], "triggers": [{ "id": "code_scanning_alert", "title": "…", "writeScope": "trigger" }] }`: the prompt, up to 10,000 characters, the automation's name for context, the tools GitHub lists for it (endpoint 9 above), up to 500, each marked when the automation already has it, and its event triggers with what their runs can change (`trigger`, GitHub's default, or `repository`) |
| Response | `{ "prompt": "…", "suggestedTools": [{ "id": "…", "reason": "…" }], "writeScope": { "triggers": ["code_scanning_alert"], "reason": "…" }, "model": "…", "aiCredits": 3.18 }`: the improved prompt; the listed tools the new prompt needs that aren't enabled yet, each with Copilot's reason; when the prompt reaches beyond the item that starts a run, the event triggers still limited to that item, with the reason; the model Copilot used; and the AI credits GitHub reported, when it reported them in full |
| Reply shape | Copilot answers with structured output: JSON in a fixed schema (`prompt`, `enableTools` with an `id` and `reason` each, and `repositoryWrites` with `needed` and `reason`) that the model enforces. The server keeps only suggested tools that were in the request and aren't enabled, at most 30, and adds the tools a chosen or enabled tool can't work without: **Commit and push changes** for **Create PR**, and **Read PR** and **Update PR draft state** for **Merge PR**. Copilot is asked to cover every step of the improved prompt, including what to do when something goes wrong: the tools that find (list and search), read, and change things, and follow-on tools such as marking a draft pull request ready before merging it. |
| Tokens | An OAuth token, such as the one `gh auth token` prints, a GitHub App user token, or a fine-grained token owned by your account with the **Copilot Requests** permission. Copilot doesn't accept classic personal access tokens, and fine-grained tokens owned by an organization can't have that permission. [Authenticating GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli) |
| AI credits | Each improvement is a Copilot request and consumes AI credits from the token owner's Copilot plan, as Copilot CLI does. One AI credit is US$0.01. The dialog shows what each improvement used. Copilot reads the automation's tool list as well as the prompt, so with the 80 or so tools GitHub lists for a repository an improvement uses about 1.5 to 2 AI credits. [Usage-based billing](https://docs.github.com/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing) |
| Model | The account's default Copilot model |
| Limits | One improvement at a time, two minutes each |

## Login with GitHub

**Login with GitHub** uses GitHub's [device flow](https://docs.github.com/en/enterprise-cloud@latest/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps#device-flow) for the console's OAuth App, **Agentic Automation Console** (client ID `Ov23ctFX3mLL9hn6cXR7`, or `AAC_GITHUB_CLIENT_ID` when set). The device flow needs only the public client ID, no client secret. github.com's login endpoints don't accept requests from browsers, so the local server makes them ([`server/githubSignIn.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/githubSignIn.ts)):

| Local route | github.com request | Purpose |
| --- | --- | --- |
| `GET /api/sign-in/github` | None | Whether this console has a client ID, so **Login with GitHub** either starts or shows how to set it up |
| `POST /api/sign-in/github/device` | `POST https://github.com/login/device/code` with the client ID and scopes `repo read:org` | Gets the code to enter at github.com/login/device, valid for 15 minutes |
| `POST /api/sign-in/github/token` | `POST https://github.com/login/oauth/access_token` with the device code | Checks whether the code has been entered and the console authorized, at the interval GitHub sets (5 seconds, plus 5 more each time GitHub asks to slow down) |
| `POST /api/sign-in/github/refresh` | `POST https://github.com/login/oauth/access_token` with `grant_type=refresh_token` | Renews an expiring token, when the next request comes within five minutes of its eight hours running out. Tokens from the device flow renew without a client secret. [Refreshing an access token](https://docs.github.com/en/enterprise-cloud@latest/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps#refreshing-an-access-token-with-a-refresh-token) |

The token and refresh token go to the browser, which keeps them in memory like a pasted token. The token works like a classic token with the `repo` and `read:org` scopes; the token permissions below apply to it as to a classic token.

## Copilot API, for following runs

The run page shows what Copilot does during a run, step by step, from the run's agent session. The REST API returns a run's state (#24) but not its activity, so the local server reads the activity from the Copilot API, as GitHub CLI's `gh agent-task view --log` does. The browser calls `GET /api/agent-sessions/{session_id}/events?after={event_id}`, with the same token and checks as every other request ([`server/agentSessions.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/agentSessions.ts)). GitHub doesn't document this endpoint, so it may change.

| | |
| --- | --- |
| Copilot API host | GitHub assigns each account a Copilot API host, such as `https://api.githubcopilot.com` or `https://api.enterprise.githubcopilot.com`. The local server asks GitHub's GraphQL API for it (`query { viewer { copilotEndpoints { api } } }`), accepts only `https://api.githubcopilot.com` or `https://api.<plan>.githubcopilot.com`, and remembers it for 10 minutes by a hash of the token. That's one GraphQL query per token every 10 minutes. |
| Request | `GET {host}/agents/sessions/{session_id}/events?page_size=500&after={event_id}`, with `X-GitHub-Api-Version: 2026-01-09`, the version GitHub CLI uses. The local server builds it: `{session_id}` and `{event_id}` must be UUIDs, the session ID goes in as one encoded path segment, and the finished URL must be on the host above. |
| Response | `{ "events": […], "total": 1135, "more": true }`: the session's events after the one given, oldest first, as GitHub sent them. `total` counts the session's events, and `more` says the page came back full, so more are already waiting. GitHub takes about as long for 500 events as for 100, so a long run loads in a few requests. A page over 16 MB, such as one holding long tool output, is asked for again 50 events at a time. |
| Polling | Every 3 seconds while the run is going, reading only the events after the last one shown, and once more after it ends |
| Tokens | Works with an OAuth token, such as the one `gh auth token` prints. GitHub may refuse other kinds of token for it; the run's state still shows, with a link to the run on GitHub. |
| Cost | Reading a session isn't a REST request, so it doesn't count against the REST rate limit, and it uses no AI credits |

## Listing your automations

The automations list, the Overview summary, and the Create quick check start from every automation you created (#5). GitHub takes about the same time for a page of that list whether it's asked for alone or alongside others: about 110 seconds at 4,000 automations, for 10 or 100 a page. Read in turn, 4,000 would take over an hour, and a browser can hold only six connections to one server. So the local server reads the pages itself, many at once, and streams them to the browser ([`server/userAutomations.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/userAutomations.ts)).

| | |
| --- | --- |
| Local route | `GET /api/user-automations?type=…`, with the same token and checks as every other request. It holds one of the four connections kept for background reads, so the rest of the app stays responsive. |
| Requests | `GET https://api.github.com/agents/automations?per_page=100&page={n}&type=…`, 16 at a time. Page 1 goes first; the rest join it once it comes back full, or once it has taken 3 seconds, the sign of a long list. Pages are asked for until one comes back short; the few already asked for past the end come back empty, and one of those that fails doesn't fail the list. |
| Response | One JSON object a line as pages arrive, in any order: `{ "page": 3, "automations": […] }`, `{ "waiting": true }` every 15 seconds while GitHub is quiet, then `{ "done": true, "pages": 45 }`, or `{ "error": … }` with GitHub's status, rate limit headers, and message. |
| Speed | 4,000 automations in about 5½ minutes, the first 1,600 after about 2. The list shows them as they arrive. |
| Limits | 5 minutes a page, a page that fails with a server error asked for once more, 8 MB a page, and 20,000 automations. The first page that can't be read ends the list, and what came before stays listed. |
| Meanwhile | From 3 seconds in, the browser also checks the organization's repositories directly (#6), up to six at once (the four connections kept for background reads and the two kept for the page), keeping only automations you created, so yours show within seconds. Repositories whose names match the list's search go first. It stops once GitHub's list is complete. If that list fails, as it can with thousands (GitHub answers `504` when a page takes too long), it goes on through every eligible repository, trying one whose check fails once more at the end, so the list still completes; any that still fail are named. Meanwhile the background branch protection check (#14) gives way, so this gets the connections and the app's full 12 requests a second: about five and a half minutes for 4,000 repositories. |

## Token permissions per endpoint

| Endpoint | Fine-grained token | Classic token |
| --- | --- | --- |
| `GET /user` | No permission needed | No scope needed |
| `GET /orgs/{org}` | No permission needed | No scope needed. Owners with `admin:org` see full details. |
| `GET /orgs/{org}/repos` | **Metadata: read**, granted automatically with repository access | `repo` to include private and internal repositories |
| `GET /user/orgs` (#25) | No permission needed | `read:org` |
| `GET /orgs/{org}/copilot/model-policies` | **Organization Administration: write**, used by an organization owner | `admin:org` or `repo`, used by an organization owner |
| Agent automation reads: #5, #6, #8, #9, #10, #22, #23, #24 | **Agent tasks: read** | `repo` |
| Agent automation writes: #7, #11, #12, #13 | **Agent tasks: write** | `repo` |
| `GET /repos/{owner}/{repo}/branches` (#14) | **Contents: read** | `repo` |
| Listing and reading rulesets (#15, #16) | **Metadata: read**; the bypass list needs write access to the ruleset | `repo` |
| `PUT /repos/{owner}/{repo}/rulesets/{ruleset_id}` (#17) | **Administration: write** | `repo`, as a repository admin |
| Organization rulesets (#18) | **Organization Administration: write**, used by an organization owner | `admin:org` |
| Enterprise rulesets (#19) | Not supported; use a classic token | `admin:enterprise`, as an enterprise owner |
| A run's activity, from the Copilot API | Not documented by GitHub; an OAuth token works | Not documented by GitHub |
| Ruleset history and versions (#20, #21) | The same as writing that ruleset: **Administration** for a repository's, **Organization Administration** for an organization's | The same as writing that ruleset |

If the organization uses SAML single sign-on, authorize the token for it. The model policy is optional: when GitHub doesn't return it, the app keeps working with GitHub's published model list and quotes GitHub's answer.

## When each call happens

```mermaid
sequenceDiagram
  autonumber
  participant App as Browser app
  participant GH as GitHub API (via the local server)
  participant CP as Copilot API (via the local server)
  Note over App,GH: Log in (with GitHub, the device flow comes first; see Login with GitHub)
  App->>GH: GET /user
  App->>GH: GET /orgs/{org}
  App->>GH: GET /orgs/{org}/repos (all pages, 4 at a time)
  App->>GH: GET /orgs/{org}/copilot/model-policies
  App->>GH: GET /repos/{owner}/{repo}/branches?protected=true (each repository, in the background)
  Note over App,GH: Create
  App->>GH: GET …/available-triggers, …/available-tools, …/automations (source repository)
  App->>GH: GET /agents/automations?type=… (quick check, unless the list has loaded; 16 pages at a time)
  App->>GH: GET /repos/{owner}/{repo}/branches?protected=true (review: selected repositories)
  loop Each selected repository, up to 6 at once
    App->>GH: GET …/{repo}/automations (re-check)
    App->>GH: POST …/{repo}/automations
    opt Copilot bypass on
      App->>GH: GET /repos/{owner}/{repo}/rulesets (branch rulesets)
      App->>GH: GET …/rulesets/{ruleset_id}, then …/history, GET and PUT back to back, then …/history twice, a second apart (each ruleset Copilot cloud agent isn't on yet; the same again to take back an entry someone else removed at that moment)
    end
  end
  Note over App,GH: View automations
  App->>GH: GET /agents/automations (list, 16 pages at a time, streamed as they arrive)
  App->>GH: GET …/automations/{automation_id}/tasks (each automation on the page: its latest run)
  Note over App,GH: Edit
  App->>GH: GET …/automations/{automation_id}
  App->>GH: GET …/automations/{automation_id} and PATCH back to back, then GET …/revisions (the same again to make a restriction saved at that moment again)
  Note over App,GH: Run
  loop Each selected automation, up to 6 at once
    App->>GH: POST …/automations/{automation_id}/tasks
  end
  Note over App,CP: Run page
  App->>GH: GET …/automations/{automation_id}/tasks (run picker)
  App->>GH: GET /agents/repos/{owner}/{repo}/tasks/{task_id} (every 10 seconds while the run is going)
  App->>CP: GET /agents/sessions/{session_id}/events?after=… (every 3 seconds while the run is going)
  Note over App,GH: Delete
  loop Each selected automation, up to 6 at once
    App->>GH: GET …/automations/{automation_id} (confirm)
    App->>GH: DELETE …/automations/{automation_id}
  end
```

The optional **Check every repository** action adds one `GET /agents/repos/{owner}/{repo}/automations` per eligible repository. It's needed only to include shared automations that other people created, because [List automations for user](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-automations-for-user) returns only automations the caller created.

### By flow

| Flow | Calls, in order | Writes |
| --- | --- | --- |
| Log in | With GitHub: the device flow, then #1 and #25, then #2 for the organization chosen. With a token: #1, #2. Then #3 in the background, and #14 for every repository, 4 at a time | None |
| Create | #8, #9, and #6 for the source repository<br>#4<br>#5 for the quick check (#6 per repository for an optional full check)<br>#14 for the selected repositories<br>Per repository: #6, then #7, then with the Copilot bypass on, #15, then per ruleset #16, #20, #16, #17, and #20 again (#21 after a same-moment change; #18 for organization rulesets and #19 for enterprise rulesets, when ticked) | One `POST` per repository, up to 6 at once, plus one `PUT` per ruleset Copilot is added to |
| View automations | #5 for the list, then #23 for each automation on the page (optional full check: #6 per repository) | None |
| Run page | #23 for the run picker, then #24 every 10 seconds and the Copilot API's session events every 3 seconds while the run is going | None |
| Repositories | #14 answers from the background check, rows on screen first | None |
| Edit | #10<br>#8, #9, and #6 for that repository<br>#4<br>#15 and #16 for the Copilot cloud agent switch<br>#22, #10, #11, then #22 again<br>#17, with #16, #20, and #21 as in Create, when the switch changed | One `PATCH`, plus one `PUT` per ruleset the agent is added to or removed from. More only to make again what someone else took away at the very same moment |
| Run | Per selected automation: #13 | One `POST` per automation, up to 6 at once |
| Delete | Per selected automation: #10, then #12 | One `DELETE` per automation, up to 6 at once |

## How requests are made

| Behavior | Detail |
| --- | --- |
| Headers | `Authorization: Bearer <token>`, `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2026-03-10`, and the `agentic-automation-console` user agent |
| Where requests go | To the page's own origin under `/api/github/`, where the local server forwards them to `https://api.github.com` |
| Page size | `per_page=100` on every list |
| Parallel pages | When the first page's `Link` header includes a `last` page, pages 2 through last load in parallel. Otherwise the app follows `next`, reusing only the query string, because GitHub may point it at an ID-based path. [Using pagination](https://docs.github.com/en/enterprise-cloud@latest/rest/using-the-rest-api/using-pagination-in-the-rest-api?apiVersion=2026-03-10) |
| Request rate | Every request is paced by a shared budget of 12 points a second (a read costs 1 point, a write 5) that can burst to 180 points, so no minute goes over GitHub's [secondary rate limit](https://docs.github.com/en/enterprise-cloud@latest/rest/using-the-rest-api/rate-limits-for-the-rest-api?apiVersion=2026-03-10) of 900 points. Reads settle at 12 a second and writes at 2.4 a second once the burst is spent. When GitHub reports a rate limit, every request waits until it lifts, then picks up at the steady pace. |
| Background reads | Browsers open at most six connections to one server, and every request goes to the local one. Background reads (the repository list, branch protection, full checks, and each list row's latest run) share four of them, so what you're doing, such as following a run, never waits behind a long scan. |
| Full checks | 4 repositories in flight at once, as background reads within the same budget |
| Writes | Creates, deletes, and runs go up to 6 at once within the budget, so a batch of about 30 finishes in seconds and bigger ones keep a pace GitHub accepts. Each task touches only its own repository and re-reads it first, so parallel writes can't duplicate anything. |
| Rate-limit retries | The app waits for `Retry-After`, then the `X-RateLimit-Reset` time, then backs off exponentially starting at one minute, for up to 3 retries |
| Uncertain results | A network failure or 5xx response on a delete is re-read before any retry, so nothing is deleted twice. A create is re-read but never sent again, since nothing ties an automation to the dropped request; it's reported as unconfirmed. Runs are never retried: an uncertain run is reported as unconfirmed, since a retry could start a second run. |
| Review pauses | A `422`, or a `403` that includes `X-Accepted-GitHub-Permissions`, pauses a bulk run so you can stop or continue |
| Stops | A `401` stops a bulk run, because every later request would fail the same way |

## Agent automation endpoints the app doesn't use yet

GitHub's agent automation API has 19 endpoints. The app uses 10 of them (#5 through #13, and #22 above). These are the other 9:

| Method | Endpoint | What it does | GitHub documentation |
| --- | --- | --- | --- |
| `GET` | `/agents/repos/{owner}/{repo}/automation-tags` | Lists the automation tags in a repository | [List automation tags in a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-automation-tags-in-a-repository) |
| `POST` | `/agents/repos/{owner}/{repo}/automation-tags` | Creates an automation tag | [Create an automation tag in a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#create-an-automation-tag-in-a-repository) |
| `GET` | `/agents/repos/{owner}/{repo}/automation-tags/{tag_id}` | Gets an automation tag | [Get an automation tag in a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#get-an-automation-tag-in-a-repository) |
| `PATCH` | `/agents/repos/{owner}/{repo}/automation-tags/{tag_id}` | Updates an automation tag | [Update an automation tag in a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#update-an-automation-tag-in-a-repository) |
| `DELETE` | `/agents/repos/{owner}/{repo}/automation-tags/{tag_id}` | Deletes an automation tag | [Delete an automation tag in a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#delete-an-automation-tag-in-a-repository) |
| `PUT` | `/agents/repos/{owner}/{repo}/automations/{automation_id}/tags/{tag_id}` | Attaches a tag to an automation | [Attach an automation tag](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#attach-an-automation-tag) |
| `DELETE` | `/agents/repos/{owner}/{repo}/automations/{automation_id}/tags/{tag_id}` | Detaches a tag from an automation | [Detach an automation tag](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#detach-an-automation-tag) |
| `GET` | `/agents/repos/{owner}/{repo}/automations/{automation_id}/revisions/{revision_id}` | Gets one revision | [Get an automation revision](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#get-an-automation-revision) |

To add one of these, see [Adding a GitHub endpoint](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Development#adding-a-github-endpoint).

## Related documentation

- [REST API endpoints for agent automations](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10)
- [REST API endpoints for repositories](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/repos?apiVersion=2026-03-10)
- [Changing the AI model for Copilot cloud agent](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/use-copilot-agents/cloud-agent/changing-the-ai-model): the source for the app's model and reasoning-effort catalog
- [Supported AI models](https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/ai-models/supported-models)
- [Models and pricing for GitHub Copilot](https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/copilot-billing/models-and-pricing#pricing-tables): the source for each model's category and its cost per 1M tokens (default tier; 1 AI credit is $0.01 USD). Max context and the reasoning levels match GitHub's own model picker.
- [Rate limits for the REST API](https://docs.github.com/en/enterprise-cloud@latest/rest/using-the-rest-api/rate-limits-for-the-rest-api?apiVersion=2026-03-10)
- [API versions](https://docs.github.com/en/enterprise-cloud@latest/rest/about-the-rest-api/api-versions?apiVersion=2026-03-10)
