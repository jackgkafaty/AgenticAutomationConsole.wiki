> **Educational content:** The console is provided “as is” for educational purposes. It isn’t an official GitHub application, GitHub doesn’t support it, and you use it at your own risk. For GitHub’s official documentation, pricing, and offerings, see [GitHub Docs](https://docs.github.com).

The Agentic Automation Console is a local web app for managing [GitHub Copilot agent automations](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10) across an organization's repositories. It looks like GitHub, in light and dark themes, and has six parts:

- **Overview.** The landing page: what the console does, and what your token can see in the organization.
- **View automations.** Every agent automation the API returns for the organization, in one list. Edit one, or run or delete any selection.
- **Follow runs.** What Copilot does during a run, step by step, as it happens.
- **Create automation.** Configure an automation once, then deploy it to one repository or thousands.
- **Repositories.** Every repository, whether it can hold automations, its branch protection, and the custom properties you pick as columns, with an export to CSV.
- **Customizations.** Define the organization's custom properties, and set their values on many repositories at once.

## Pages

| Page | What it covers |
| --- | --- |
| [What the app does](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/What-the-app-does) | Every screen and flow, from signing in to deploying, and the safety checks around each write |
| [API reference](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/API-reference) | Every GitHub REST endpoint the console calls, why and where, the token permission each one needs, and a link to GitHub's documentation |
| [Architecture](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/Architecture) | How the browser app, the local server, and GitHub fit together, including pagination, rate limiting, retries, and security |
| [User guide](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/User-guide) | Tokens, running the console with Docker or Node.js, step-by-step walkthroughs, and troubleshooting |
| [Development](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/Development) | Project layout, scripts, tests, conventions, the container image and how it's published, and adding an endpoint |

## At a glance

- **Live data only.** Everything on screen comes from the GitHub REST API, version `2026-03-10`, except a run's activity, which comes from the Copilot API. The agent automation endpoints are in public preview.
- **Built for scale.** The list of automations you created loads 16 pages at a time and shows them as they arrive, even with thousands. An optional full check lists each repository in parallel, paced to stay within GitHub's rate limits.
- **Careful writes.** Each automation write goes to one repository, up to 6 at once, and each repository is checked again right before its write. Custom property values go 30 repositories per request. Every result is reported per repository.
- **Login with GitHub, or a token.** Sign in with GitHub's device flow, as GitHub CLI does, or with a personal access token. The browser keeps the token in memory only, and a local server that listens only on `127.0.0.1` forwards an allowlist of routes to `api.github.com`.
- **Looks like GitHub.** Light and dark themes and GitHub's fonts, and it installs as a progressive web app.

```mermaid
flowchart LR
  user([You]) --> app["Browser app<br/>React + TypeScript"]
  app -- "same-origin /api/github/*" --> companion["Local server<br/>127.0.0.1 only"]
  companion -- "HTTPS, X-GitHub-Api-Version: 2026-03-10" --> github[("api.github.com")]
```

## Quick start

With Docker, there's nothing else to install. The image runs on Windows, macOS, and Linux:

```sh
docker pull ghcr.io/jackgkafaty/agentic-automation-console:latest
docker run --rm -p 127.0.0.1:4173:4173 ghcr.io/jackgkafaty/agentic-automation-console:latest
```

Open <http://127.0.0.1:4173>, then choose **Login with GitHub** or **Login with a token**.

Or, with Node.js 22.12 or later:

```sh
npm install
npm run dev
```

Then open <http://127.0.0.1:5173>. The [user guide](https://github.com/jackgkafaty/AgenticAutomationConsole/wiki/User-guide) lists the token permissions.
