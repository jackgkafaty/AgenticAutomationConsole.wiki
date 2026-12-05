The app is a React single-page app paired with a small API companion that runs on your computer. There's no backend service and no database. The browser holds the session, and GitHub holds the data.

```mermaid
flowchart LR
  subgraph browser["Browser"]
    ui["Pages and components<br/>src/pages, src/components"]
    state["Session, checks, job runner<br/>src/state"]
    client["API client<br/>throttle · pagination · retries<br/>src/api"]
    sw["Service worker<br/>app shell only"]
    ui --> state --> client
  end
  subgraph companion["API companion (Vite plugin, loopback only)"]
    guard["Request guard<br/>origin · route allowlist · limits"]
  end
  client -- "/api/github/* + Bearer token<br/>same origin at 127.0.0.1, or cross-origin from the GitHub Pages copy" --> guard
  guard -- "pinned X-GitHub-Api-Version: 2026-03-10" --> gh[("api.github.com")]
```

## Why there's an API companion

GitHub's agent automation endpoints reject browser cross-origin requests: the CORS preflight to `/agents/*` returns `401` or `404`. So the browser can't call `api.github.com` directly. Instead, it calls paths under `/api/github/`, and a companion built into the Vite dev and preview servers forwards them ([`server/githubProxy.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/githubProxy.ts)). When the app runs locally, those calls are same-origin. The GitHub Pages copy makes them cross-origin to the companion on your computer.

The companion is deliberately narrow:

| Guard | Behavior |
| --- | --- |
| Loopback only | The `Host` header must be `127.0.0.1`, `localhost`, or `[::1]`. |
| Same origin, or the hosted copy | `Origin`, when present, must match the page's own origin, or be an allowed hosted copy (see [Hosted copy on GitHub Pages](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Architecture#hosted-copy-on-github-pages)). For same-origin calls, `Sec-Fetch-Site` must be `same-origin` when present. Every request must also carry the app's `X-Automation-Console` header. |
| Route allowlist | Only the 12 routes in the [API reference](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/API-reference) are forwarded, each with its allowed methods and query parameters. Owner, repository, and automation ID segments are validated by pattern. Anything else is rejected before it leaves your computer. |
| Token format | The `Authorization` header must look like a GitHub token (`Bearer` or `token`). The companion forwards it but never stores or logs it. Only writes are logged, and only their method, path, and status. |
| Limits | Request bodies are capped at 1 MiB, and upstream calls time out after 30 seconds. |
| Redirects | Only `GET` requests follow redirects, at most 3, and only within `api.github.com`, so the token never goes to another host. |
| Pinned version | Every request carries `X-GitHub-Api-Version: 2026-03-10`, `Accept: application/vnd.github+json`, and the app's user agent. |
| Response headers | Only headers the app needs are passed back: pagination (`Link`), rate limits, `Retry-After`, request ID, SSO, OAuth scopes, and accepted permissions. |

## Hosted copy on GitHub Pages

The same build is published at <https://jackgkafaty.github.io/AgenticAutomation_CLI/>. GitHub's agent automation endpoints reject browser cross-origin requests, so the hosted copy still needs the companion on your computer:

- **Choosing where to send requests.** When the page isn't served from `127.0.0.1`, `localhost`, or `[::1]`, the client sends requests to the companion address (`http://127.0.0.1:4173` by default) instead of its own origin. The Connect page lets you change the address and checks, without a token, that the companion answers before asking for one. The address is saved in `localStorage`. It's a local URL, not a secret.
- **Allowed origins.** The companion accepts cross-origin requests only from the origin of `package.json`'s `homepage` (`https://jackgkafaty.github.io`), plus any origins listed, comma-separated, in the `AAC_ALLOWED_ORIGINS` environment variable. The `Host` header must still be this computer, and every other guard still applies.
- **Preflight.** The companion answers CORS preflight itself for allowed origins, with the allowed methods (`GET`, `POST`, `PATCH`, `DELETE`) and headers. It also returns `Access-Control-Allow-Private-Network: true`, which Chrome requires before a public site can reach a loopback address. Vite's built-in CORS handling is turned off so it can't answer first. Preflights from any other origin get `403`.
- **Readable headers.** Responses to allowed origins expose `Link`, the rate-limit headers, `Retry-After`, the request ID, SSO, OAuth scopes, and accepted permissions, so pagination and error handling work cross-origin.
- **Content Security Policy.** `connect-src` also allows `http://127.0.0.1:*` and `http://localhost:*`, and nothing else beyond the page's own origin.

Browsers may ask for permission before a public site can reach apps on your computer. Chrome calls this local network access.

## Request pipeline in the browser

[`src/api/client.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/api/client.ts) sends every request. [`src/api/github.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/api/github.ts) wraps each endpoint in a typed function.

- **Throttle.** Request starts are spaced so the whole app makes at most **12 requests per second**, under GitHub's secondary rate limit.
- **Parallel pagination.** Lists use `per_page=100`. When the first response's `Link` header includes a `last` page, the remaining pages load in parallel: 6 at a time for organization repositories, 4 for automations. Otherwise the client follows `next` links, reusing only their query string, because GitHub can point `next` at an ID-based path.
- **Rate-limit retries.** On a primary or secondary rate limit, the client waits for `Retry-After`, then for `X-RateLimit-Reset`, then backs off exponentially from one minute, for up to 3 retries ([`src/api/retry.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/api/retry.ts)).
- **Errors that say what to do.** API errors keep their status, rate-limit details, SSO header, and accepted permissions, so messages can say what to fix ([`src/api/errors.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/api/errors.ts)).
- **Cancellation.** Every call accepts an `AbortSignal`, so leaving a screen or pressing Stop cancels pending reads and waits.

## Checks: quick and full

Reviews use [`useRepoCheck`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/state/useRepoCheck.ts) in two speeds:

| Check | How | Cost |
| --- | --- | --- |
| Quick | One paginated `GET /agents/automations`, then filtered by organization, name, and type in the browser | 1 request per 100 automations you created |
| Full (optional) | `GET /agents/repos/{owner}/{repo}/automations` for each eligible repository, 8 in flight at once | 1 request per repository: about 6 minutes for 4,000 repositories at 12 per second |

The quick check returns only automations you created. The full check also finds shared automations other people created. In Create, a failed quick check falls back to the full check automatically. In Edit and Delete, a failed quick check offers **Try again** or the full check instead, so a scan of thousands of repositories never starts unprompted. While a full check runs, the quick results stay on screen, and you can stop it at any time.

## Bulk writes: the job runner

[`useJobRunner`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/state/useJobRunner.ts) runs Create and Delete as a queue of per-repository tasks:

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

- Tasks run **one at a time, at least 1 second apart**.
- **Stop** cancels waits and pending tasks, but never a write that's already in flight.
- After you continue past a review pause, later rejections in the same run don't pause it again.
- Every task records a result: succeeded, skipped, failed, or uncertain. The results ledger and CSV report come from these records.

Each write task protects itself:

| Task | Before the write | If the outcome is uncertain |
| --- | --- | --- |
| Create ([`src/pages/create/plan.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/pages/create/plan.ts)) | Lists the repository's automations again and skips it if a matching name and type now exists | Lists the repository again. It counts as created if the automation is there, and otherwise retries once. |
| Delete ([`src/pages/delete/plan.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/pages/delete/plan.ts)) | Gets the automation by ID and skips it if its name or type changed. A `404` means it was already deleted. | Gets it by ID again. It counts as deleted on a `404`, and otherwise retries once. |
| Edit | Sends only the changed fields in one `PATCH` | Shows the error, and you can save again |

An outcome is uncertain when the connection drops or GitHub returns a `5xx` error.

## Session and security

- **Token in memory only.** [`SessionProvider`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/state/SessionProvider.tsx) keeps the client, user, organization, and repository list in React state. Nothing about the session is written to storage, so a refresh signs you out.
- **Navigation guard.** While a bulk run is active, the app blocks leaving the page.
- **Content Security Policy.** Production builds inject a strict CSP right after `<meta charset>` ([`server/contentSecurityPolicy.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/contentSecurityPolicy.ts)):
  - `default-src 'self'`
  - `script-src` limited to `'self'` and a SHA-256 hash of the inline theme script
  - `connect-src 'self'` and `font-src 'self'`
  - `img-src` adds only GitHub avatars
  - `object-src 'none'` and `form-action 'none'`
- **No referrer.** `referrer` is set to `no-referrer`.
- **Theme only in storage.** The light or dark choice is the only thing saved, in `localStorage`.

## Progressive web app

- `public/manifest.webmanifest` defines the app name, icons, theme colors, and shortcuts for Create, Edit, and Delete. Each shortcut opens `?action=create`, `?action=edit`, or `?action=delete`, and that action starts right after you connect.
- The build generates `sw.js` ([`server/serviceWorker.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/serviceWorker.ts)), versioned by a hash of the bundle. It precaches the app shell, fonts, and icons, and loads pages network-first, so the app opens even when the server is down.
- The service worker never intercepts non-`GET` requests, `/api/` paths, requests with an `Authorization` header, or cross-origin requests. GitHub data and tokens are never cached.
- It's registered only in production builds, so it doesn't affect hot reload during development.

## Source layout

| Path | Contents |
| --- | --- |
| `server/` | Vite plugins: the API companion, the CSP injector, and the service worker generator, with tests |
| `src/api/` | HTTP client, typed GitHub endpoint functions, error classes, retry policy, `Link` header parsing, and API types |
| `src/state/` | Session context, quick and full checks, the job runner, theme, and PWA install handling |
| `src/lib/` | Pure logic: drafts and payloads, triggers, tools, models, eligibility, the automation inventory, listbox helpers, and formatting |
| `src/pages/` | Connect, Home, and the Create, Edit, and Delete flows, with each flow's planning logic |
| `src/components/` | UI building blocks (`ui/`), the automation form (`automation/`), the repository picker (`repos/`), and run progress and ledgers (`run/`) |
| `src/styles/` | Theme tokens, Sass mixins, and global styles |
| `public/` | Favicon, PWA manifest, and icons |
| `scripts/` | Icon generator (Node built-ins only) |
| `.github/workflows/` | `deploy-pages.yml`: tests and builds on every push to `main`, then deploys the GitHub Pages copy with GitHub's Pages actions |
