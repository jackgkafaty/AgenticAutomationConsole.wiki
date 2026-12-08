The app is a React single-page app paired with a small local server that runs on your computer. There's no backend service and no database. The browser holds the session, and GitHub holds the data.

```mermaid
flowchart LR
  subgraph browser["Browser"]
    ui["Pages and components<br/>src/pages, src/components"]
    state["Session, checks, job runner<br/>src/state"]
    client["API client<br/>throttle · pagination · retries<br/>src/api"]
    ui --> state --> client
  end
  subgraph companion["Local server (Vite plugin, loopback only)"]
    guard["Request guard<br/>origin · route allowlist · limits"]
  end
  client -- "/api/github/* + Bearer token<br/>same origin at 127.0.0.1" --> guard
  guard -- "pinned X-GitHub-Api-Version: 2026-03-10" --> gh[("api.github.com")]
  guard -- "a run's session events" --> cp[("Copilot API<br/>api.*.githubcopilot.com")]
  guard -- "Login with GitHub (device flow)" --> ghlogin[("github.com/login")]
```

## Why there's a local server

GitHub's agent automation endpoints reject browser cross-origin requests: the CORS preflight to `/agents/*` returns `401` or `404`. So the browser can't call `api.github.com` directly. Instead, it calls paths under `/api/github/`, and a local server built into the Vite dev and preview servers forwards them ([`server/githubProxy.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/githubProxy.ts)). Those calls are same-origin.

The local server is deliberately narrow:

| Guard | Behavior |
| --- | --- |
| Loopback only | The `Host` header must be `127.0.0.1`, `localhost`, or `[::1]`. |
| Same origin | `Origin`, when present, must match the page's own origin, and `Sec-Fetch-Site` must be `same-origin` when present. Every request must also carry the app's `X-Automation-Console` header. |
| Route allowlist | Only the routes in the [API reference](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/API-reference) are forwarded, each with its allowed methods and query parameters. Owner, repository, and automation ID segments are validated by pattern. Anything else is rejected before it leaves your computer. |
| Token format | The `Authorization` header must look like a GitHub token (`Bearer` or `token`). The local server forwards it but never stores or logs it. Only writes are logged, and only their method, path, and status. |
| Limits | Request bodies are capped at 1 MiB, and upstream calls time out after 30 seconds. |
| Redirects | Only `GET` requests follow redirects, at most 3, and only within `api.github.com`, so the token never goes to another host. |
| Pinned version | Every request carries `X-GitHub-Api-Version: 2026-03-10`, `Accept: application/vnd.github+json`, and the app's user agent. |
| Response headers | Only headers the app needs are passed back: pagination (`Link`), rate limits, `Retry-After`, request ID, SSO, OAuth scopes, and accepted permissions. |

## Prompt improvement with Copilot

The local server also serves `POST /api/copilot/improve-prompt` ([`server/copilotPrompt.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/copilotPrompt.ts)), with the same loopback, same-origin, app header, and token checks as the GitHub routes. It asks Copilot to rewrite a prompt through the [Copilot SDK](https://github.com/microsoft/copilot-sdk), which runs the Copilot runtime on this computer, or in the container. Copilot gets nothing but the prompt and the automation's tool list, and can only answer with JSON in a fixed shape:

| Guard | Behavior |
| --- | --- |
| Own runtime | Each improvement starts its own Copilot runtime process, in the SDK's `empty` mode, which turns off the runtime's optional features. The process is stopped as soon as the answer arrives. |
| Only this token | The runtime signs in with the token from the request and nothing else: stored Copilot CLI and GitHub CLI sign-ins, and tokens in the environment, aren't used. Classic personal access tokens are refused before Copilot is asked, since Copilot doesn't accept them. |
| Clean environment | The runtime gets an empty environment apart from `PATH`, a temporary `HOME`, and proxy and certificate settings when they're set. |
| Throwaway home | Its Copilot home and working folder is a new temporary folder, deleted afterwards. Nothing in `~/.copilot` applies (settings, MCP servers, skills, plugins, or instructions), and the prompt isn't kept. |
| No tools | Copilot gets no tools, and every permission request is refused. Its instructions are replaced with the app's own, and the prompt and tool list are passed as information, never as instructions. |
| Checked suggestions | Copilot answers in a JSON schema the model enforces: the improved prompt, the listed tools it needs that aren't enabled yet, with a reason each, and whether runs started by events must change anything in the repository. The server keeps only tools that were in the request and aren't enabled, at most 30, with each reason on one line, and adds the tools a chosen or enabled tool can't work without, by GitHub's tool IDs: pushing the working branch for opening a pull request, and reading and readying a pull request for merging it. A wider write scope is suggested only for event triggers still limited to the item that started the run. The dialog applies only what the person keeps checked, and never removes a permission. |
| Limits | Prompts of up to 10,000 characters, one improvement at a time, two minutes each. Closing the dialog or the page stops it. |
| Logs | Only the outcome is logged, never the prompt, the reply, or the token. |

## Login with GitHub

**Login with GitHub** runs GitHub's device flow through the local server ([`server/githubSignIn.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/githubSignIn.ts)), with the same loopback, same-origin, and app header checks as the GitHub routes:

| Guard | Behavior |
| --- | --- |
| No secret | The device flow needs only the OAuth App's public client ID, built in or set with `AAC_GITHUB_CLIENT_ID`. There's no client secret to ship or keep. |
| github.com's login only | The server calls just `https://github.com/login/device/code` and `https://github.com/login/oauth/access_token`, following no redirects, with a 15-second timeout and a 64 KB answer limit. |
| Checked answers | Codes, tokens, and refresh tokens must have GitHub's shapes, and the address the page opens must be on github.com. |
| Nothing kept | Tokens pass to the page, which keeps them in memory like a pasted one. The server never stores or logs them. |
| Renewal in the page | For an OAuth App with expiring tokens, the page's API client renews the token when a request comes within five minutes of its expiry: once, for every request waiting on it. The old token and refresh token stop working the moment GitHub issues new ones. Requests never fail because of renewal: if GitHub refuses the refresh token, renewal stops and requests carry on with the current token until GitHub rejects it, which ends a scan or bulk run like any rejected token; a failure that can pass, such as a dropped connection, is tried again 30 seconds later. |

After login, the page lists the account's organizations and checks the one chosen, then opens the console as with a token. **Switch organization** returns to that list with the same client, so no new login is needed.

## Following runs

The run page reads a run's activity from its agent session, through `GET /api/agent-sessions/{session_id}/events` on the local server ([`server/agentSessions.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/agentSessions.ts)), with the same loopback, same-origin, app header, and token checks as the GitHub routes:

| Guard | Behavior |
| --- | --- |
| Fixed shape | The path holds a session ID, and the query at most one `after` event ID, both UUIDs. Only `GET` is allowed. |
| Built by the server | The server builds the Copilot API URL itself and checks it where it's built: the host must be one of GitHub's, the IDs lowercase UUIDs, and the session ID goes in as one encoded path segment. The finished URL must still be on that host and that one path, so nothing in a request can point it at another host or route. |
| GitHub's hosts only | The Copilot API host comes from GitHub's GraphQL API for the token, and must be `https://api.githubcopilot.com` or `https://api.<plan>.githubcopilot.com`, with no path, query, or credentials. Anything else is refused, and redirects aren't followed, so the token never goes to another host. |
| Kept by hash | The host is remembered for 10 minutes, keyed by a SHA-256 hash of the token, never the token itself, for at most 50 tokens. |
| Limits | Upstream calls time out after 30 seconds, and responses over 16 MB are refused; a page that big is asked for again 50 events at a time. |
| Passed through | Events go to the browser unread, and are never logged or stored. |
| Shown as text | The browser shows the agent's output as text, and its messages as Markdown without raw HTML, with images as text, so nothing from a run loads remote content. |

## Listing your automations

GitHub's list of the automations you created (`GET /agents/automations`) takes close to two minutes a page once you have thousands, and its pages come back just as fast read together. The local server reads them 16 at a time through `GET /api/user-automations` ([`server/userAutomations.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/userAutomations.ts)), with the same loopback, same-origin, app header, and token checks as the GitHub routes, and streams each page to the browser as it arrives. The list fills in as they do, and stays if loading stops.

| Guard | Behavior |
| --- | --- |
| Fixed shape | Only `GET`, with at most one `type`, `personal` or `shared`. |
| GitHub's list only | Every request goes to `https://api.github.com/agents/automations`, with the page and type set by the server. Redirects aren't followed, so the token goes nowhere else. |
| Limits | 16 pages in flight, 5 minutes and 8 MB a page, and 200 pages. A page that fails with a server error is asked for once more. |
| Rate limits | A rate limit GitHub reports reaches the browser with its headers, which pauses every request until it lifts. |
| Kept alive | A `{ "waiting": true }` line every 15 seconds while GitHub is quiet. |
| Checked directly meanwhile | In the browser, from 3 seconds in, each repository's own list (`GET /agents/repos/{owner}/{repo}/automations`) is read up to six at once, on the four connections kept for background reads and the two kept for the page, and what you created shows at once. Repositories whose names match the list's search go first ([`src/lib/searchFirstOrder.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/lib/searchFirstOrder.ts)), each checked once however the search changes. It stops when GitHub's list is complete, and goes on through every eligible repository if that list fails, trying one whose check fails once more after the rest. Meanwhile the background branch protection check gives way, except for rows on screen, selected repositories, and exports, so this gets the app's full 12 requests a second. |

## Request pipeline in the browser

[`src/api/client.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/api/client.ts) sends every request. [`src/api/github.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/api/github.ts) wraps each endpoint in a typed function.

- **Writes the allowlist permits.** `POST`, `PATCH`, and `DELETE` for automations, and `PUT` only for repository, organization, and enterprise rulesets, which the Copilot bypass uses.
- **Throttle.** Every request is paced by a shared budget of 12 points a second (a read costs 1 point, a write 5) that can burst to 180 points, so no minute goes over GitHub's [secondary rate limit](https://docs.github.com/en/enterprise-cloud@latest/rest/using-the-rest-api/rate-limits-for-the-rest-api?apiVersion=2026-03-10) of 900 points. When GitHub reports a rate limit, every request waits until it lifts, not only the one that hit it, then resumes at the steady pace.
- **Parallel pagination.** Lists use `per_page=100`. When the first response's `Link` header includes a `last` page, the remaining pages load in parallel, 4 at a time, as for organization repositories. Your automations' list has no `last` page and is read by the local server instead ([Listing your automations](#listing-your-automations)). Otherwise the client follows `next` links, reusing only their query string, because GitHub can point `next` at an ID-based path.
- **Background reads.** Browsers open at most six connections to one server, and every request goes to the local one. Reads nobody is waiting on, such as the repository list, the branch protection check, full checks, and each list row's latest run, share four of them, so what you're doing, such as following a run, never waits behind a long scan.
- **Rate-limit retries.** On a primary or secondary rate limit, the client waits for `Retry-After`, then for `X-RateLimit-Reset`, then backs off exponentially from one minute, up to 15 minutes a wait, for up to 3 retries ([`src/api/retry.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/api/retry.ts)). Create, delete, and run jobs keep waiting for as long as GitHub asks rather than marking a repository failed: a rate-limited request was refused, so nothing was written and sending it again can't duplicate anything. **Stop** ends the wait. While a job runs, a screen wake lock keeps the computer from sleeping.
- **Errors that say what to do.** API errors keep their status, rate-limit details, SSO header, and accepted permissions, so messages can say what to fix ([`src/api/errors.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/api/errors.ts)).
- **Cancellation.** Every call accepts an `AbortSignal`, so leaving a screen or pressing Stop cancels pending reads and waits.

## Checks: quick and full

Reviews use [`useRepoCheck`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/state/useRepoCheck.ts) in two speeds:

| Check | How | Cost |
| --- | --- | --- |
| Quick | `GET /agents/automations`, read 16 pages at a time by the local server and listed as they arrive, then filtered by organization, name, and type in the browser. Create's check reuses the list once it has loaded | 1 request per 100 automations you created |
| Full (optional) | `GET /agents/repos/{owner}/{repo}/automations` for each eligible repository, 8 in flight at once | 1 request per repository: about 6 minutes for 4,000 repositories at 12 per second |

The quick check returns only automations you created. The full check also finds shared automations other people created. In Create, a failed quick check falls back to the full check automatically. In Edit and Delete, a failed quick check offers **Try again** or the full check instead, so a scan of thousands of repositories never starts unprompted. While a full check runs, the quick results stay on screen, and you can stop it at any time.

## Pages and navigation

[`Workspace`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/pages/Workspace.tsx) is the signed-in shell: GitHub's header, the **Overview** and **Agent Automation** tabs, the collapsible Agent Automation sidebar (**View automations** and **Repositories**), and the current page. Pages are state, not URLs: [`AutomationsPage`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/pages/AutomationsPage.tsx) is the hub, Create opens from its **New automation** button, and Edit, Run, and Delete open from its rows or its selection, then return to it. The list's filters and selection survive the round trip.

`Workspace` also owns the automation list, [`useAutomationInventory`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/state/useAutomationInventory.ts), so the hub, the Overview summary, and the tab bar share one copy. Saved edits, deletions, and deploys update it in place, without asking GitHub for the whole list again: a deploy hands back the automations of yours it created, or found already there, as GitHub returned them. Only **Reload list** loads it again: the quick pass, or, once every repository has been checked, every repository again. Then each repository's automations stay listed until it has been checked again, and **Stop checking** goes back to the list as it was. [`ScanStatus`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/pages/ScanStatus.tsx) shows repository loading and the full check's progress in the tab bar on every page.

## Bulk writes: the job runner

[`useJobRunner`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/state/useJobRunner.ts) runs Create, Run, and Delete as a queue of tasks, one per repository for Create and one per selected automation for Run and Delete:

```mermaid
stateDiagram-v2
  [*] --> running
  running --> paused: Pause (after the current repository)
  paused --> running: Resume
  running --> review: 422, or 403 with missing permissions
  review --> running: Continue with the rest
  review --> stopped: Stop
  running --> stopped: Stop, or 401
  running --> completed: All repositories done
  completed --> [*]
  stopped --> [*]
```

- Creates, deletes, and runs go **up to 6 at once**, paced by the client's point budget.
- **Pause** and a review pause hold back the next task; tasks already in flight finish first.
- **Stop** cancels waits and pending tasks, but never a write that's already in flight. No create or bypass list write starts after Stop, and a write that already landed is still reported.
- After you continue past a review pause, later rejections in the same run don't pause it again.
- Every task records a result: succeeded, skipped, failed, or uncertain. The results ledger and CSV report come from these records.

Each write task protects itself:

| Task | Before the write | If the outcome is uncertain |
| --- | --- | --- |
| Create ([`src/pages/create/plan.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/pages/create/plan.ts)) | Lists the repository's automations again and skips it if a matching name and type now exists | Lists the repository again, but claims nothing and never sends the create again: nothing ties an automation to the dropped request, and a second create could duplicate it. It's reported as **Unconfirmed**, pointing at the automation if exactly one with this name exists and you created it, and no bypass list changes. |
| Delete ([`src/pages/delete/plan.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/pages/delete/plan.ts)) | Gets the automation by ID and skips it if its name or type changed. A `404` means it was already deleted. | Gets it by ID again. It counts as deleted on a `404`, and otherwise retries once. |
| Run ([`src/pages/run/plan.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/pages/run/plan.ts)) | Sends one manual run with the optional context. A `409` (usage limit reached) stops the batch. | Reported as unconfirmed and never retried, since a retry could start a second run. |
| Edit | Sends only the changed fields in one `PATCH` | Shows the error, and you can save again |

An outcome is uncertain when the connection drops or GitHub returns a `5xx` error.

## Session and security

- **Token in memory only.** [`SessionProvider`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/state/SessionProvider.tsx) keeps the client, user, organization, and repository list in React state. The token is never written to storage, so a refresh signs you out. The only session data kept is each repository's branch protection answer with GitHub's ETag, in the tab's `sessionStorage` (repository IDs, ETags, and yes or no), so signing in again asks GitHub with conditional requests that don't count against the hourly limit. It's cleared when the tab closes.
- **No framing.** Both local servers send `frame-ancestors 'none'` and `X-Frame-Options: DENY` with every response, including the API companion's, so no other site can load the console in a frame and lay misleading controls over it. The preview server sends the build's whole policy as a header too; the dev server can't, because hot reload needs inline scripts. A `<meta>` policy can't forbid framing, because browsers ignore `frame-ancestors` there. As a last line, the app refuses to start inside a frame.
- **Bypass lists never give back access someone just took away.** GitHub replaces a ruleset's whole bypass list on every write, and has no conditional write. So the app notes the ruleset's newest version, reads the list, and writes it with Copilot cloud agent added or removed, back to back on turns taken together, checking Stop right before writing. Then it reads the history twice, a second apart. Its own version must be by you, stamped within moments of the write, hold exactly the list it wrote, and stay the newest on both reads; the same account saving from somewhere else counts as someone else. A version saved between the one it read and its own came from someone else at the same moment, and the app's write undid it. Whatever they removed, or narrowed to a smaller bypass mode (pull requests only, then always, then exempt), is taken back at once: the app reads the list again and writes it with only those entries removed or narrowed again, wherever they're still as its write left them. That write never adds or widens an entry, it's checked the same way, up to three writes, and it runs to the end even after Stop. When the app's own version can't be found, or a write may or may not have landed, every version since the read counts, which can only take away more. What they added or widened isn't redone, since that would give access: the repository is marked **Unconfirmed**, naming it. A write stopped by a rate limit starts over from a new read instead of being resent, and if the history can't be read first, nothing is written.
- **Edits can't undo someone else's.** An update replaces each field it sends whole, triggers and tools included. Right before saving, the app reads the automation again, back to back with the save. If someone else changed a field, trigger, or trigger setting this edit also changes since the editor opened, it stops. Otherwise it makes this edit's changes to what it just read, trigger by trigger, setting by setting, and tool by tool, so everything else they changed stays, such as a narrower write scope. A schedule's settings depend on each other, so a schedule counts as one setting. After saving, it reads the revisions: its own is the one stamped with the exact time GitHub gave the save, by you, holding the values it sent, and the version it started from is the one stamped with the time it read. Any revision between them came from someone else at the same moment, the same account elsewhere included. Whatever it took away or narrowed (a trigger or tool removed, a trigger's runs limited to the triggering item or no longer started by Copilot's activity, write access required, or the automation turned off) is made again at once, never widening anything, and checked the same way. Its other changes the save replaced are reported with those fields; saving the same value twice isn't. When the save's own revision can't be found, or the connection drops while saving, every revision since the read counts.
- **Navigation guard.** While a bulk run is active, the app blocks leaving the page.
- **Content Security Policy.** Production builds inject a strict CSP right after `<meta charset>` ([`server/contentSecurityPolicy.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/contentSecurityPolicy.ts)):
  - `default-src 'self'`
  - `script-src` limited to `'self'` and a SHA-256 hash of the inline theme script
  - `style-src 'self'`: only the app's own style sheets. The prompt editor, [CodeMirror](https://codemirror.net), normally adds its styles in a `<style>` element, which this refuses, so [`src/lib/editorStyles.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/lib/editorStyles.ts) puts them in a constructed style sheet adopted by the page instead. No `'unsafe-inline'` is needed.
  - `connect-src 'self'` and `font-src 'self'`
  - `img-src` adds only GitHub avatars, `https://github.com` for the model provider logos GitHub's own picker uses, and `https://github.githubassets.com` for the Copilot animation GitHub shows on github.com/copilot, used on the overview, in Improve prompt, and while a run is live
  - `object-src 'none'` and `form-action 'none'`
  - no `unsafe-eval`: nothing in the app uses `eval` or `new Function`
- **No referrer.** `referrer` is set to `no-referrer`.
- **Theme only in storage.** The light or dark choice is the only thing saved, in `localStorage`.

## Progressive web app

- `public/manifest.webmanifest` defines the app name, icons, theme colors, and shortcuts for View automations and Create automation. Each shortcut opens `?action=view` or `?action=create`, and that page opens right after you connect. Older `?action=edit` and `?action=delete` shortcuts open the automations list.
- The app has no service worker. One registered on a reusable localhost port stays in the browser after the server stops, and keeps answering for whatever app runs on that port next. So the console registers none and serves no `sw.js`.
- Earlier builds registered one. When the app loads where that worker's caches exist, it unregisters it (only a registration at the app's own scope with the script `./sw.js`) and deletes those caches. A console window still open keeps the old worker until it closes, but it handles no new page loads.
- Chrome and Edge don't require a service worker to install an app, so **Install app** still works.

## Container

The [container image](https://github.com/jackgkafaty/AgenticAutomation_CLI/tree/main/Container) serves the same production build with a small production server, `Container/server.mjs`, instead of `vite preview`. It loads the app's own local server (`server/githubProxy.ts`, `server/githubSignIn.ts`, `server/copilotPrompt.ts`, `server/agentSessions.ts`, and `server/userAutomations.ts`) and security policy (`server/contentSecurityPolicy.ts`), so everything above applies unchanged. The image includes the Copilot SDK with the Copilot runtime for its platform, which runs as the same unprivileged `node` user and works in a temporary folder under `/tmp` that it deletes. Inside the container the server listens on every interface, because a container can't publish a server that listens only on `127.0.0.1`. Publishing it with `-p 127.0.0.1:4173:4173` keeps it reachable only from the computer running it, and the local server still refuses requests not addressed to `localhost` or `127.0.0.1`, as does Vite's host check. A request it can't read, such as one with a malformed URL, gets `400`, and one that fails anywhere gets `500`; neither stops the server for anyone else. The token stays in the browser tab; the container keeps nothing.

## Source layout

| Path | Contents |
| --- | --- |
| `server/` | Vite plugins: the local server's GitHub proxy, GitHub login, Copilot prompt improvement, agent session reader, and list of your automations, and the CSP injector and anti-framing headers, with tests |
| `src/api/` | HTTP client, typed GitHub endpoint functions, the Copilot prompt improvement call, error classes, retry policy, `Link` header parsing, and API types |
| `src/state/` | Session context, quick and full checks, the job runner, theme, and PWA install handling |
| `src/lib/` | Pure logic: drafts and payloads, triggers, tools, models, eligibility, the automation inventory, listbox helpers, and formatting |
| `src/pages/` | Login (`connect/`), the signed-in shell (header, tabs, sidebar), Overview, the automations hub, Repositories, the run page, and the Create, Edit, Run, and Delete flows, with each flow's planning logic |
| `src/components/` | UI building blocks (`ui/`), the automation form (`automation/`), the repository picker (`repos/`), and run progress and ledgers (`run/`) |
| `src/styles/` | Theme tokens with GitHub Primer's light and dark values, Sass mixins, and global styles |
| `public/` | Favicon, PWA manifest, and icons |
| `scripts/` | Icon generator (Node built-ins only) |
| `Container/` | The container image: Dockerfile, its ignore file, and the production server, `server.mjs`. Its workflow is `.github/workflows/container.yml` |
