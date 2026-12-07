The app talks only to the [GitHub REST API](https://docs.github.com/en/enterprise-cloud@latest/rest?apiVersion=2026-03-10), and it pins [API version](https://docs.github.com/en/enterprise-cloud@latest/rest/about-the-rest-api/api-versions?apiVersion=2026-03-10) `2026-03-10` on every request. Requests go from the browser to the app's local server, which forwards an allowlist of routes to `https://api.github.com`. [Architecture](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Architecture) explains why.

> [!NOTE]
> The agent automation endpoints are in public preview and subject to change.

## Endpoints the app uses

| # | Method | Endpoint | Purpose in the app | Used in | GitHub documentation |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET` | `/user` | Confirms the token works and identifies who is signed in. For classic tokens, the `X-OAuth-Scopes` response header shows which scopes the token has. | Connect | [Get the authenticated user](https://docs.github.com/en/enterprise-cloud@latest/rest/users/users?apiVersion=2026-03-10#get-the-authenticated-user) |
| 2 | `GET` | `/orgs/{org}` | Confirms the organization exists and the token can see it, and supplies the name and avatar in the header. | Connect | [Get an organization](https://docs.github.com/en/enterprise-cloud@latest/rest/orgs/orgs?apiVersion=2026-03-10#get-an-organization) |
| 3 | `GET` | `/orgs/{org}/repos` | Loads every repository in the organization: 100 per page, with pages fetched 6 at a time. Each repository's visibility, archived state, and your permissions decide whether it can host an automation. | Right after connecting. The list feeds the Create repository picker, eligibility, and full checks. | [List organization repositories](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/repos?apiVersion=2026-03-10#list-organization-repositories) |
| 4 | `GET` | `/orgs/{org}/copilot/model-policies` | Read once, when the organization loads. The model picker offers only the cloud agent models the policy enables, and lists the ones it disables grayed out (unconfigured models, and models that follow a disabled default availability, count as disabled). It sends each model's name exactly as the policy gives it. Choosing a disabled model is blocked. If the enterprise sets model policy through enterprise teams, GitHub answers `404` and the app reads the enterprise's policy instead (#23, #24). | Create and Edit (Model section) | [Get model policies for an organization](https://docs.github.com/en/enterprise-cloud@latest/rest/copilot/copilot-model-policy-management?apiVersion=2026-03-10#get-model-policies-for-an-organization) |
| 5 | `GET` | `/agents/automations` | Lists every automation **you created** across all repositories, personal and shared, in one paginated call with pages fetched 4 at a time. This one call powers the automations list, the Overview summary, and the Create quick check. | Overview, View automations, Create (review) | [List automations for user](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-automations-for-user) |
| 6 | `GET` | `/agents/repos/{owner}/{repo}/automations` | Lists one repository's automations: every shared automation, including other people's, plus your personal ones. It serves five uses:<br>• Optional full checks.<br>• The re-check right before each create.<br>• Settling a create the network left uncertain.<br>• Fallback searches.<br>• ID suggestions for the "Other automations" triggers. | View automations, Create, Edit | [List automations for a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-automations-for-a-repository) |
| 7 | `POST` | `/agents/repos/{owner}/{repo}/automations` | Creates the configured automation in each selected repository. | Create (deploy) | [Create an automation for a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#create-an-automation-for-a-repository) |
| 8 | `GET` | `/agents/repos/{owner}/{repo}/automations/available-triggers` | Lists the triggers GitHub supports for a repository, with each trigger's filter fields. The app builds the trigger picker and its fields from this response. | Create and Edit (Triggers section) | [List available automation triggers for a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-available-automation-triggers-for-a-repository) |
| 9 | `GET` | `/agents/repos/{owner}/{repo}/automations/available-tools` | Lists the tool groups and MCP servers an automation can use in a repository. The app builds the tool picker from this response. | Create and Edit (Permissions section) | [List available automation tools for a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-available-automation-tools-for-a-repository) |
| 10 | `GET` | `/agents/repos/{owner}/{repo}/automations/{automation_id}` | Loads an automation's full configuration, including its prompt, so you can edit it. Delete also uses it to confirm an automation still has the name and type it had when you selected it, and to settle a deletion the network left uncertain. | Edit, Delete | [Get an automation](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#get-an-automation) |
| 11 | `PATCH` | `/agents/repos/{owner}/{repo}/automations/{automation_id}` | Saves an edit. Only the fields you changed are sent. | Edit (save) | [Update an automation](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#update-an-automation) |
| 12 | `DELETE` | `/agents/repos/{owner}/{repo}/automations/{automation_id}` | Deletes each selected automation. | Delete (run) | [Delete an automation](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#delete-an-automation) |
| 13 | `POST` | `/agents/repos/{owner}/{repo}/automations/{automation_id}/tasks` | Starts each selected automation once, with `event: manual` and optional context of up to 10,000 characters. GitHub answers `202` with a task ID and creates the task in the background. | Run | [Run an automation](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#run-an-automation) |
| 14 | `GET` | `/repos/{owner}/{repo}/branches?protected=true&per_page=1` | Fills the **Branch protection** column: **Yes** when any branch is protected by a classic branch protection rule or a ruleset. One call per repository, six at a time within the app's 12 requests a second. Rows on screen, the repositories selected in Create, and **Recheck** go first; the background check waits while fewer than 250 requests of the hourly quota are left. Answers are remembered for the session. Signing in again in the same tab sends `If-None-Match` with the earlier ETag, so unchanged answers come back as `304` and don't count against the hourly rate limit. | Repositories, Create (repositories and review) | [List branches](https://docs.github.com/en/enterprise-cloud@latest/rest/branches/branches?apiVersion=2026-03-10#list-branches) |
| 15 | `GET` | `/repos/{owner}/{repo}/rulesets?includes_parents=true&targets=branch` | Lists every branch ruleset that applies to the repository: its own, and the organization's and enterprise's, with where each comes from. | Create (deploy) and Edit, with the Copilot cloud agent bypass | [Get all repository rulesets](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/rules?apiVersion=2026-03-10#get-all-repository-rulesets) |
| 16 | `GET` | `/repos/{owner}/{repo}/rulesets/{ruleset_id}` | Reads a repository ruleset's bypass list, to see whether Copilot cloud agent is on it and to change it. GitHub returns the list only to callers with write access to the ruleset, and the app never changes a ruleset whose list it couldn't read. | Create (deploy) and Edit, with the Copilot cloud agent bypass | [Get a repository ruleset](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/rules?apiVersion=2026-03-10#get-a-repository-ruleset) |
| 17 | `PUT` | `/repos/{owner}/{repo}/rulesets/{ruleset_id}` | Sends only `bypass_actors`: the list it read with Copilot cloud agent added (`Integration`, app ID 1143301, `always`) or, in Edit, removed. The rest of the ruleset stays as it is. | Create (deploy) and Edit (save), with the Copilot cloud agent bypass | [Update a repository ruleset](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/rules?apiVersion=2026-03-10#update-a-repository-ruleset) |
| 18 | `GET`, `PUT` | `/orgs/{org}/rulesets/{ruleset_id}` | The same for an organization ruleset, once per deploy however many repositories it covers. Only when **Also change organization rulesets** is ticked. | Create (deploy, with the Copilot bypass on) | [Organization rulesets](https://docs.github.com/en/enterprise-cloud@latest/rest/orgs/rules?apiVersion=2026-03-10) |
| 19 | `GET`, `PUT` | `/enterprises/{enterprise}/rulesets/{ruleset_id}` | The same for an enterprise ruleset, once per run. Only when **Also change enterprise rulesets** is ticked. | Create (deploy) and Edit (save), with the Copilot bypass on | [Enterprise rulesets](https://docs.github.com/en/enterprise-cloud@latest/rest/enterprise-admin/rules?apiVersion=2026-03-10) |
| 20 | `GET` | `/repos/{owner}/{repo}/rulesets/{ruleset_id}/history?per_page=100`, `/orgs/{org}/rulesets/{ruleset_id}/history`, `/enterprises/{enterprise}/rulesets/{ruleset_id}/history` | Reads the ruleset's newest versions right before each bypass list write, then twice after it, a second apart. The app's own version is by you, stamped within moments of the write, holds exactly the list written, and stays the newest on both reads. A version saved between the one the app read and its own came from someone else at the same moment and was undone by the app's write, so the repository is reported for review. If the history can't be read first, the bypass list isn't changed. | Create (deploy) and Edit (save), with the Copilot cloud agent bypass | [Get repository ruleset history](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/rules?apiVersion=2026-03-10#get-repository-ruleset-history) |
| 21 | `GET` | `…/rulesets/{ruleset_id}/history/{version_id}` (repository, organization, or enterprise) | Reads the bypass list of versions around the write: yours from those moments, to find the app's own, and the one its write replaced, to name what was undone. Nothing is written again. | Create (deploy) and Edit (save), with the Copilot cloud agent bypass | [Get repository ruleset version](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/rules?apiVersion=2026-03-10#get-repository-ruleset-version) |
| 22 | `GET` | `/agents/repos/{owner}/{repo}/automations/{automation_id}/revisions?per_page=100` | Reads the automation's newest revisions after saving an edit, up to three times a second apart. The save's own revision and the version it started from are found by the exact times GitHub stamped them, and any change someone else saved in between is reported with the fields the save replaced. | Edit (save) | [List revisions for an automation](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-revisions-for-an-automation) |
| 23 | `GET` | `/orgs/{org}/teams?per_page=100` | Only when the enterprise sets model policy through enterprise teams: reads the organization's teams a page at a time until it finds an enterprise team, whose API address names the enterprise. | Create and Edit (Model section) | [List teams](https://docs.github.com/en/enterprise-cloud@latest/rest/teams/teams?apiVersion=2026-03-10#list-teams) |
| 24 | `GET` | `/enterprises/{enterprise}/copilot/model-policies` | The enterprise's model policy, which applies when it sets model policy through enterprise teams. The picker offers only models the whole enterprise enables, and grays out disabled ones and ones it leaves to its enterprise teams. | Create and Edit (Model section) | [Get model policies for an enterprise](https://docs.github.com/en/enterprise-cloud@latest/rest/enterprise-admin/ai-controls?apiVersion=2026-03-10#get-model-policies-for-an-enterprise) |

All of these routes, and nothing else, are on the local server's allowlist in [`server/githubProxy.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/githubProxy.ts). The typed functions that call them live in [`src/api/github.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/api/github.ts).

## Token permissions per endpoint

| Endpoint | Fine-grained token | Classic token |
| --- | --- | --- |
| `GET /user` | No permission needed | No scope needed |
| `GET /orgs/{org}` | No permission needed | No scope needed. Owners with `admin:org` see full details. |
| `GET /orgs/{org}/repos` | **Metadata: read**, granted automatically with repository access | `repo` to include private and internal repositories |
| `GET /orgs/{org}/copilot/model-policies` | **Organization Administration: write**, used by an organization owner | `admin:org` or `repo`, used by an organization owner |
| `GET /orgs/{org}/teams` | **Members: read** | `read:org` |
| `GET /enterprises/{enterprise}/copilot/model-policies` | Used by an enterprise owner, or someone the enterprise allows to read its AI controls | `read:enterprise` or `copilot`, used by an enterprise owner |
| Agent automation reads: #5, #6, #8, #9, #10, #22 | **Agent tasks: read** | `repo` |
| Agent automation writes: #7, #11, #12, #13 | **Agent tasks: write** | `repo` |
| `GET /repos/{owner}/{repo}/branches` (#14) | **Contents: read** | `repo` |
| Listing and reading rulesets (#15, #16) | **Metadata: read**; the bypass list needs write access to the ruleset | `repo` |
| `PUT /repos/{owner}/{repo}/rulesets/{ruleset_id}` (#17) | **Administration: write** | `repo`, as a repository admin |
| Organization rulesets (#18) | **Organization Administration: write**, used by an organization owner | `admin:org` |
| Enterprise rulesets (#19) | Not supported; use a classic token | `admin:enterprise`, as an enterprise owner |
| Ruleset history and versions (#20, #21) | The same as writing that ruleset: **Administration** for a repository's, **Organization Administration** for an organization's | The same as writing that ruleset |

If the organization uses SAML single sign-on, authorize the token for it. The model policy is optional: when neither the organization's nor the enterprise's can be read, the app keeps working with GitHub's published model list and says what access is missing.

## When each call happens

```mermaid
sequenceDiagram
  autonumber
  participant App as Browser app
  participant GH as GitHub API (via the local server)
  Note over App,GH: Connect
  App->>GH: GET /user
  App->>GH: GET /orgs/{org}
  App->>GH: GET /orgs/{org}/repos (all pages, 6 at a time)
  App->>GH: GET /orgs/{org}/copilot/model-policies (on 404 in enterprise teams mode: GET /orgs/{org}/teams, then /enterprises/{enterprise}/copilot/model-policies)
  App->>GH: GET /repos/{owner}/{repo}/branches?protected=true (each repository, in the background)
  Note over App,GH: Create
  App->>GH: GET …/available-triggers, …/available-tools, …/automations (source repository)
  App->>GH: GET /agents/automations?type=… (quick check)
  App->>GH: GET /repos/{owner}/{repo}/branches?protected=true (review: selected repositories)
  loop Each selected repository, up to 6 at once
    App->>GH: GET …/{repo}/automations (re-check)
    App->>GH: POST …/{repo}/automations
    opt Copilot bypass on
      App->>GH: GET /repos/{owner}/{repo}/rulesets (branch rulesets)
      App->>GH: GET …/rulesets/{ruleset_id}, then …/history, GET and PUT back to back, then …/history twice, a second apart (each ruleset Copilot cloud agent isn't on yet)
    end
  end
  Note over App,GH: View automations
  App->>GH: GET /agents/automations (list)
  Note over App,GH: Edit
  App->>GH: GET …/automations/{automation_id}
  App->>GH: GET …/automations/{automation_id} and PATCH back to back, then GET …/revisions
  Note over App,GH: Run
  loop Each selected automation, up to 6 at once
    App->>GH: POST …/automations/{automation_id}/tasks
  end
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
| Connect | #1, #2, then #3 in the background, then #23 for every repository, 100 at a time, and #14 for any it can't answer | None |
| Create | #8, #9, and #6 for the source repository<br>#4<br>#5 for the quick check (#6 per repository for an optional full check)<br>#14 for the selected repositories<br>Per repository: #6, then #7, then with the Copilot bypass on, #15, then per ruleset #16, #20, #16, #17, and #20 again (#21 after a same-moment change; #18 for organization rulesets and #19 for enterprise rulesets, when ticked) | One `POST` per repository, up to 6 at once, plus one `PUT` per ruleset Copilot is added to |
| View automations | #5 for the list (optional full check: #6 per repository) | None |
| Repositories | #14 answers from the background check, rows on screen first | None |
| Edit | #10<br>#8, #9, and #6 for that repository<br>#4<br>#15 and #16 for the Copilot cloud agent switch<br>#22, #10, #11, then #22 again<br>#17, with #16, #20, and #21 as in Create, when the switch changed | One `PATCH`, plus one `PUT` per ruleset the agent is added to or removed from |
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
| Full checks | 8 repositories in flight at once, within the same budget |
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
| `GET` | `/agents/repos/{owner}/{repo}/automations/{automation_id}/tasks` | Lists the tasks (runs) an automation started | [List tasks for an automation in a repository](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10#list-tasks-for-an-automation-in-a-repository) |

To add one of these, see [Adding a GitHub endpoint](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Development#adding-a-github-endpoint).

## Related documentation

- [REST API endpoints for agent automations](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10)
- [REST API endpoints for repositories](https://docs.github.com/en/enterprise-cloud@latest/rest/repos/repos?apiVersion=2026-03-10)
- [Changing the AI model for Copilot cloud agent](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/use-copilot-agents/cloud-agent/changing-the-ai-model): the source for the app's model and reasoning-effort catalog
- [Supported AI models](https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/ai-models/supported-models)
- [Models and pricing for GitHub Copilot](https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/copilot-billing/models-and-pricing#pricing-tables): the source for each model's category and its cost per 1M tokens (default tier; 1 AI credit is $0.01 USD). Max context and the reasoning levels match GitHub's own model picker.
- [Rate limits for the REST API](https://docs.github.com/en/enterprise-cloud@latest/rest/using-the-rest-api/rate-limits-for-the-rest-api?apiVersion=2026-03-10)
- [API versions](https://docs.github.com/en/enterprise-cloud@latest/rest/about-the-rest-api/api-versions?apiVersion=2026-03-10)
