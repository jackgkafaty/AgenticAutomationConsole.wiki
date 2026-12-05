## Stack

| Area | Choice |
| --- | --- |
| UI | React 19, TypeScript 6 (strict, `erasableSyntaxOnly`) |
| Styling | Sass modules on shared theme tokens (`src/styles/_tokens.scss`), with light and dark themes |
| Build and dev server | Vite 8, plus three local plugins: the API companion, the CSP injector, and the service worker generator |
| Tests | Vitest 5 |
| Linting | ESLint 10 with `typescript-eslint` and `eslint-plugin-react-hooks` 7 (React Compiler rules) |
| Icons and type | Primer Octicons, Mona Sans (self-hosted through Fontsource), and Primer's system and monospace font stacks |
| Markdown preview | `react-markdown` with `remark-gfm` |

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the app and API companion with hot reload at <http://127.0.0.1:5173> |
| `npm run build` | Type-checks, then builds the production site into `dist/` |
| `npm run preview` | Serves an existing `dist/` build, with the API companion, at <http://127.0.0.1:4173> |
| `npm run local` | Runs `build`, then `preview` |
| `npm run typecheck` | Runs the TypeScript project build (`tsc -b`) |
| `npm run lint` | Runs ESLint |
| `npm test` | Runs every Vitest suite once |
| `npm run icons` | Regenerates the PWA icons from the brand mark, using only Node built-ins |

Node.js 22.12 or later is required. If npm 12 refuses tarballs from your registry's storage host with `EALLOWREMOTE`, run `npm install --allow-remote=all` for that install.

## Tests

| Suite | Covers |
| --- | --- |
| `server/githubProxy.test.ts` | The route and method allowlist, rejecting path traversal and unexpected queries, the request guards, and forwarding with the pinned version and pagination headers |
| `server/serviceWorker.test.ts` | Precaching the app shell, never intercepting API calls, writes, or requests with a token, and opening offline |
| `src/lib/draft.test.ts` | Create payloads, and update payloads that send only changed fields |
| `src/lib/parsing.test.ts` | Organization input, pagination links (including ID-based paths), exact-name matching, and Markdown editing |
| `src/lib/inventory.test.ts` | Grouping the user-wide automation list by repository, de-duplicating, and filtering |
| `src/lib/listbox.test.ts` | Dropdown keyboard navigation, type-to-find, and filtering |
| `src/pages/create/plan.test.ts` | The quick create plan, parallel pagination, and the deploy task's re-check before creating |
| `src/pages/delete/plan.test.ts` | Delete matching and name suggestions |

Run everything before a commit:

```sh
npm run typecheck && npm run lint && npm test && npm run build
```

## Conventions

- **Live data only.** The app shows only what GitHub returns. Don't add sample or mock data to the app.
- **Start from the API's automation list.** Flows that act on existing automations start from `GET /agents/automations`, never from a repository picker. They offer the per-repository scan only as an explicit option, for shared automations other people created.
- **Theme tokens for every color.** Components use `var(--cp-*)` custom properties from `src/styles/_tokens.scss` and never hard-code colors. Check every UI change in both themes. Add `?scoutTheme=light` or `?scoutTheme=dark` to the URL to force one.
- **One dropdown component.** Single-select controls use `Dropdown` from `src/components/ui/Dropdown.tsx`, with `ListOption[]` options inside a `Field`. Don't use native `<select>`.
- **Effects get a block body.** A custom ESLint rule rejects expression-bodied `useEffect`, `useLayoutEffect`, and `useInsertionEffect` callbacks, because React calls whatever an effect returns as its cleanup. Also avoid calling `setState` synchronously inside an effect body, which the React Compiler rules flag.
- **Erasable TypeScript only.** `erasableSyntaxOnly` rules out `enum` and constructor parameter properties.
- **Pure logic lives in `src/lib/` or a flow's `plan.ts`**, with tests next to it. Components stay thin.
- **Write paths are idempotent.** Every bulk write re-checks state right before it writes, and settles an uncertain outcome with a fresh read before retrying. Keep both properties for any new write.

## Adding a GitHub endpoint

1. **Allow the route in the companion.** Add it to `ROUTES` in [`server/githubProxy.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/server/githubProxy.ts), with its methods, a segment pattern for each path parameter, and only the query parameters it needs. Add a case to `server/githubProxy.test.ts`.
2. **Add a typed function.** Add it to [`src/api/github.ts`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/src/api/github.ts), using `call` for single requests or `paginate` for lists. Validate the response shape and throw `UnexpectedResponseError` when it doesn't match.
3. **Handle its errors.** Use `describeError` for messages. For bulk writes, return a `halt` of `'stop'` for authentication errors and `'review'` for configuration errors, as the existing create and delete tasks do.
4. **Document it.** Add a row to the [API reference](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/API-reference): method, path, purpose, where it's used, the token permission, and a link to GitHub's documentation, including `?apiVersion=2026-03-10` and the endpoint's anchor.

## Build output

`npm run build` writes a static site to `dist/` with relative asset paths:

- `index.html`, with a strict Content Security Policy injected after `<meta charset>`. The hash of the inline theme script is computed during the build.
- Hashed JavaScript, CSS, and Mona Sans `woff2` files.
- `sw.js`, the service worker, whose precache list and version come from the build output.
- `manifest.webmanifest` and the icons from `public/`.

## Deployment

The app is published to GitHub Pages at <https://jackgkafaty.github.io/AgenticAutomation_CLI/>:

- [`.github/workflows/deploy-pages.yml`](https://github.com/jackgkafaty/AgenticAutomation_CLI/blob/main/.github/workflows/deploy-pages.yml) runs on every push to `main`, and can also be started by hand from the **Actions** tab. Its **Test and build** job installs with `npm ci --ignore-scripts`, runs the tests, builds, and uploads `dist/` as a Pages artifact. Its **Deploy** job publishes that artifact with `actions/deploy-pages` to the `github-pages` environment.
- The repository's Pages source is **GitHub Actions**. To check, go to **Settings → Pages → Build and deployment**.
- The same build works locally and on Pages, because the client decides at runtime whether to call its own origin or the companion on this computer. [Architecture](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Architecture#hosted-copy-on-github-pages) has the details.
- If the hosted copy ever moves, update `homepage` in `package.json`, since that's the origin the companion trusts. To allow another origin without changing the code, set `AAC_ALLOWED_ORIGINS` (comma-separated) before `npm run local`.

## Editing this wiki

The wiki is its own Git repository. Edit pages on GitHub, or clone it:

```sh
git clone https://github.com/jackgkafaty/AgenticAutomation_CLI.wiki.git
```

Each Markdown file is a page named after the file, and `_Sidebar.md` holds the navigation. When you add or change a GitHub endpoint, update [API reference](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/API-reference) in the same change.
