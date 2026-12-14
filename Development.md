To contribute, start with [CONTRIBUTING.md](https://github.com/jackgkafaty/AgenticAutomationConsole/blob/main/CONTRIBUTING.md). It covers bug reports, the project's rules, and the checks to run before a pull request.

## Stack

| Area | Choice |
| --- | --- |
| UI | React 19, TypeScript 6 (strict, `erasableSyntaxOnly`) |
| Styling | Sass modules on shared theme tokens (`src/styles/_tokens.scss`), with light and dark themes |
| Build and dev server | Vite 8, plus two local plugins: the local server and the CSP injector |
| Tests | Vitest 5 |
| Linting | ESLint 10 with `typescript-eslint` and `eslint-plugin-react-hooks` 7 (React Compiler rules) |
| Icons and type | Primer Octicons; Primer's system and monospace font stacks; and [Mona Sans](https://github.com/github/mona-sans) (SIL Open Font License 1.1, self-hosted from `@fontsource-variable/mona-sans`) for the console's name on the sign-in screen |
| Markdown preview | `react-markdown` with `remark-gfm`, styled as GitHub renders Markdown |
| Prompt editor | [CodeMirror 6](https://codemirror.net) (`@codemirror/*` and `@lezer/markdown`) with GitHub-flavored Markdown, in its own chunk that loads with the Create and Edit forms |
| Copilot | [`@microsoft/copilot-sdk`](https://github.com/microsoft/copilot-sdk), pinned to an exact version, for prompt improvement. It's the server's only run-time npm package. The browser libraries are `devDependencies` because the build bundles them |

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the console and its local server with hot reload at <http://127.0.0.1:5173> |
| `npm run build` | Type-checks, then builds the production site into `dist/` |
| `npm run preview` | Serves an existing `dist/` build, with the local server, at <http://127.0.0.1:4173> |
| `npm run local` | Runs `build`, then `preview` |
| `npm run prod` | Runs `build`, then serves the result with the container's production server, `Container/server.mjs`, at <http://127.0.0.1:4173>. Needs Node.js 22.18 or later, which loads the console's TypeScript server modules directly. Add `-- --port 8080` to use another port |
| `npm run typecheck` | Runs the TypeScript project build (`tsc -b`) |
| `npm run lint` | Runs ESLint |
| `npm test` | Runs every Vitest suite once |
| `npm run icons` | Regenerates the PWA icons from the brand mark, using only Node.js built-ins |

Node.js 22.12 or later is required. `npm install` adds the Copilot SDK's runtime for your platform, about 200 MB. If npm 12 refuses tarballs from your registry's storage host with `EALLOWREMOTE`, run `npm install --allow-remote=all` for that install.

Keep every `resolved` URL in `package-lock.json` on `https://registry.npmjs.org/`, which the container build uses. Installing through a company mirror can write the mirror's URLs for new packages. Change those back before committing, since the integrity hashes are the same.

## Tests

| Suite | Covers |
| --- | --- |
| `server/userAutomations.test.ts` | Listing your automations: request checks; reading pages several at a time until one comes back short; requesting more pages while a slow first page loads; passing on a refused page with its rate limit headers; ignoring a failed page past the end; and the streamed lines |
| `server/agentSessions.test.ts` | Reading a run's session events: path and query checks; keeping the session ID to one path segment in the Copilot API URL; accepting only GitHub's Copilot API hosts; refusing other pages, methods, and requests without a token before calling GitHub; and requesting smaller pages when a page is too large |
| `src/api/client.test.ts` | Background reads sharing four connections so other requests go out at once, and a cancelled read that stops waiting for a connection |
| `src/lib/runLog.test.ts` | Turning a session's events into a run's timeline: one step per tool call with its fullest output, the instructions, the agent's messages, problems the run reported, and naming tools by what they did |
| `src/lib/runState.test.ts` | Choosing which run to show when GitHub lists a finished run before one still running |
| `server/githubSignIn.test.ts` | GitHub login: the client ID setting; reading GitHub's codes, tokens, and renewals; refusing other pages, methods, and login without an OAuth App before calling GitHub; and the exact requests to github.com |
| `server/githubProxy.test.ts` | The route and method allowlist, rejecting path traversal and unexpected queries, the request guards, and never calling GitHub without a token or with a non-JSON body |
| `src/api/retry.test.ts` | Bulk jobs that keep waiting out rate limits, and the backoff when GitHub gives no hint |
| `src/lib/automationSave.test.ts` | Finding an edit's own revision by its exact time, what a save at the same moment replaced, and which restrictions to reapply |
| `src/lib/copilotBypass.test.ts` | Naming what someone else changed in a bypass list at the same moment as the console's write, and reapplying only their removals and narrowings |
| `src/lib/draft.test.ts` | Blocking models the organization's policy disables, spelling out trigger permission changes, applying an edit to the latest version setting by setting, and reapplying restrictions without widening anything |
| `src/lib/models.test.ts` | Building the model picker from the organization's model policy, using only the names it gives |
| `src/lib/parsing.test.ts` | Reading the organization from a name or github.com address, and Markdown editor formatting |
| `src/lib/directCheckSummary.test.ts` | What the list says after checking each repository: reporting every eligible repository as checked only when each one was, and naming failures and early stops |
| `src/lib/searchFirstOrder.test.ts` | The order in which repositories are checked while your automations load: search matches first, and each repository once |
| `src/state/protectionQueue.test.ts` | The branch protection check queue: priorities, claims, rechecks, holding background checks, and giving way to other work |
| `src/lib/customProperties.test.ts` | Custom properties: name rules, checking values against the property before anything is sent, skipping repositories that already show a value (an inherited default or a reordered multi select included), the values a repository shows after a write, and naming the repository GitHub rejected |
| `src/pages/customizations/plan.test.ts` | Setting values in batches: repositories started together go 30 to a request, those already set send nothing, and a rejected repository fails alone while the rest of its batch is sent again |
| `src/pages/create/plan.test.ts` | Which repositories the create flow sets custom properties on: the ones that have the automation after the deploy, never the failed, unconfirmed, or blocked ones |

Tests never use made-up GitHub data or a stand-in GitHub. They test logic through pure functions with minimal inputs. Check flows that call GitHub in the running console, signed in to your organization.

Run everything before a commit:

```sh
npm run typecheck && npm run lint && npm test && npm run build
```

## Conventions

- **Live data only.** The console shows only what GitHub returns. Don't add sample or mock data to it.
- **Start from the API's automation list.** Flows that act on existing automations start from `GET /agents/automations`, never from a repository picker. They offer the per-repository scan only as an explicit option, for shared automations other people created.
- **Theme tokens for every color.** In components, use `var(--cp-*)` custom properties from `src/styles/_tokens.scss`, and never hard-code colors. Check every UI change in both themes. Add `?scoutTheme=light` or `?scoutTheme=dark` to the URL to force one.
- **One dropdown component.** Use `Dropdown` from `src/components/ui/Dropdown.tsx` for single-select controls, with `ListOption[]` options inside a `Field`, and its `multiple` mode for checkbox lists such as **Columns**. It works inside dialogs too. Don't use native `<select>`.
- **Green for the main action.** Page actions, exports, and bulk actions use the primary (green) button, such as **New property**, **Export CSV**, and **Run** on a selection. Row actions use the default button, and deletes use the danger button.
- **Effects get a block body.** A custom ESLint rule rejects expression-bodied `useEffect`, `useLayoutEffect`, and `useInsertionEffect` callbacks, because React calls whatever an effect returns as its cleanup. Also avoid calling `setState` synchronously inside an effect body; the React Compiler rules flag it.
- **Erasable TypeScript only.** `erasableSyntaxOnly` rules out `enum` and constructor parameter properties.
- **Thin components.** Put pure logic in `src/lib/` or a flow's `plan.ts`, with tests next to it.
- **Write paths never write twice.** Every bulk write rechecks state right before it writes and settles an uncertain outcome with a fresh read. A delete may retry once, but a create or a run is never sent again, and the console claims nothing it can't tell came from its own request. Custom property values are the one exception, since setting the same values twice changes nothing: a request whose outcome is unknown is sent once more. Keep these properties for any new write.

## Adding a GitHub endpoint

1. **Allow the route in the local server.** Add it to `ROUTES` in [`server/githubProxy.ts`](https://github.com/jackgkafaty/AgenticAutomationConsole/blob/main/server/githubProxy.ts), with its methods, a segment pattern for each path parameter, and only the query parameters it needs. Add a case to `server/githubProxy.test.ts`.
2. **Add a typed function.** Add it to [`src/api/github.ts`](https://github.com/jackgkafaty/AgenticAutomationConsole/blob/main/src/api/github.ts), using `call` for single requests or `paginate` for lists. Validate the response shape and throw `UnexpectedResponseError` when it doesn't match.
3. **Handle its errors.** Use `describeError` for messages. For bulk writes, return a `halt` of `'stop'` for authentication errors and `'review'` for configuration errors, as the existing create and delete tasks do.
4. **Document it.** Add a row to the [API reference](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/API-reference): method, path, purpose, where it's used, the token permission, and a link to GitHub's documentation with `?apiVersion=2026-03-10` and the endpoint's anchor.

## Build output

`npm run build` writes a static site to `dist/` with relative asset paths:

- `index.html`, with a strict Content Security Policy injected after `<meta charset>`. The build computes the hash of the inline theme script.
- Hashed JavaScript and CSS files. The prompt editor is a separate chunk (`PromptEditor-*.js`), so it isn't part of the console's first load. So are the Customizations pages and the create flow's review panel, which keeps the main bundle under Vite's 800 kB warning.
- `manifest.webmanifest` and the icons from `public/`.

## Container image

Everything container-related is in [`Container/`](https://github.com/jackgkafaty/AgenticAutomationConsole/tree/main/Container), except the workflow, because GitHub reads workflows only from `.github/workflows`. The console itself isn't changed for the container.

| File | Purpose |
| --- | --- |
| [`Container/Dockerfile`](https://github.com/jackgkafaty/AgenticAutomationConsole/blob/main/Container/Dockerfile) | Builds the image in three stages: the console, the server's npm package, and the image |
| [`Container/Dockerfile.dockerignore`](https://github.com/jackgkafaty/AgenticAutomationConsole/blob/main/Container/Dockerfile.dockerignore) | Keeps `node_modules`, `dist`, and Git data out of the build context |
| [`Container/server.mjs`](https://github.com/jackgkafaty/AgenticAutomationConsole/blob/main/Container/server.mjs) | The production server on port 4173, also run by `npm run prod`. It listens on `127.0.0.1` unless given `--host` (the image passes `--host 0.0.0.0`) and takes `--port`. It serves `dist/`, caches hashed assets for a year, refuses host names other than `localhost` and IP addresses, and stops on Ctrl+C or `docker stop` |
| [`.github/workflows/container.yml`](https://github.com/jackgkafaty/AgenticAutomationConsole/blob/main/.github/workflows/container.yml) | Builds and publishes the image to GitHub Container Registry |

How the image is built:

1. **Build.** Runs `npm ci` from `package-lock.json`, then `npm run build`, natively on the build machine. The output in `dist/` is the same for every platform.
2. **Server dependencies.** Runs `npm ci --omit=dev`, also natively on the build machine, to install the Copilot SDK with `--os=linux --libc=musl` and the target's CPU. That way npm picks the Copilot runtime for the image's platform, and the arm64 image still builds on an amd64 runner without emulation.
3. **Image.** Starts from `node:24-alpine` and adds `dist/`, `server/`, the Copilot SDK, `package.json`, and `Container/server.mjs`, in the same layout as the repository. The files belong to root, and the container runs as the `node` user, which can read them but not change them. The server listens on every interface inside the container, because a server listening only on `127.0.0.1` can't be published. The image also has a health check.

The image doesn't use `vite preview`, which [Vite says isn't meant as a production server](https://vite.dev/guide/static-deploy). Its production server, `Container/server.mjs`, loads the console's `server/githubProxy.ts`, `server/githubSignIn.ts`, `server/copilotPrompt.ts`, `server/agentSessions.ts`, `server/userAutomations.ts`, and `server/contentSecurityPolicy.ts` as TypeScript, so the proxy, login, prompt improvement, run log, list of your automations, and security headers match `vite preview` exactly. It answers a request it can't read with `400` and one that fails with `500`, and keeps running. `npm run prod` runs the same server without Docker; `npm run local` still uses `vite preview`.

The workflow builds `linux/amd64` and `linux/arm64` whenever the console's or the container's files change on `main`, for `v*` tags, and on demand. It publishes `latest` and `sha-<commit>` for `main`, and the version for tags, with build provenance and an SBOM. Pull requests build without publishing. Actions are pinned to commit SHAs. The package is public.

If the image ever needs more of the repository at run time than `dist/`, `server/`, and `package.json`, add it to the Dockerfile's last stage and to the workflow's `paths`. `server.mjs` imports the console's server modules directly, so keep their syntax erasable (the repository's TypeScript settings already require that). The Copilot SDK, imported when a prompt is improved, is their only npm package at run time. Add any other package they need to the server dependencies stage.

To build locally, run `docker build -f Container/Dockerfile -t agentic-automation-console .` from the repository root. The build needs `registry.npmjs.org`, or a company npm mirror that carries every locked version, passed as a build secret (`--secret id=npmrc,src=<npmrc file>`).

On 2026-12-06 the Microsoft npm feed didn't carry `minimatch` 11.0.10, so building through it failed, and the published image was the way to run the console. To test the image's last two stages through such a mirror anyway, build the console with `npm run build`, copy `dist/` to `<folder>/app/dist`, and add `--build-context build=<folder>` so that folder stands in for the build stage.

## Editing this wiki

The wiki is its own Git repository. Edit pages on GitHub, or clone it:

```sh
git clone https://github.com/jackgkafaty/AgenticAutomationConsole.wiki.git
```

Each Markdown file is a page named after the file, and `_Sidebar.md` holds the navigation. When you add or change a GitHub endpoint, update the [API reference](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/API-reference) in the same change.
