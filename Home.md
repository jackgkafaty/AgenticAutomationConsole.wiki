> **Educational content:** This application is provided “as is” for educational purposes. It isn’t an official GitHub application, GitHub doesn’t provide support for it, and you use it at your own risk. For GitHub’s official documentation, pricing and offerings, please visit [GitHub Docs](https://docs.github.com).

The Agentic Automation Console is a local web app for managing [GitHub Copilot agent automations](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10) across every repository in an organization. It looks like GitHub itself, in light and dark, and covers:

- **Overview.** The landing page: the app, and what your token can see in the organization.
- **View automations.** Every agent automation the API returns for the organization, in one list. Edit one, or run or delete any selection.
- **Follow runs.** See what Copilot does during a run, step by step, as it happens.
- **Create automation.** Configure an automation once, then deploy it to one repository or thousands.
- **Repositories.** Every repository, whether it can hold automations, and its branch protection, with an export to CSV.

## Pages

| Page | What it covers |
| --- | --- |
| [What the app does](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/What-the-app-does) | Every screen and flow (connect, overview, view automations with edit, run, and delete, following a run, create and mass-deploy, repositories) and the safety checks around each write |
| [API reference](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/API-reference) | Every GitHub REST endpoint the app calls, why and where it calls it, the token permission each needs, and a direct link to GitHub's documentation |
| [Architecture](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Architecture) | How the browser app, the local server, and GitHub fit together, including pagination, rate limiting, retries, and security |
| [User guide](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/User-guide) | Tokens, running the app with Docker or Node.js, step-by-step walkthroughs, and troubleshooting |
| [Development](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Development) | Project layout, scripts, tests, conventions, the container image and how it's published, and how to add a new endpoint |

## At a glance

- **Live data only.** Everything on screen comes from the GitHub REST API, version `2026-03-10`, except a run's activity, which comes from the Copilot API. The agent automation endpoints are in public preview.
- **Built for scale.** One list holds every automation you created across all repositories, read 16 pages at a time and shown as it arrives, even for thousands. Optional full checks list each repository in parallel, throttled to stay within GitHub's rate limits.
- **Careful writes.** Writes run one repository at a time. Each repository is checked again right before its write, and every result is reported per repository.
- **Login with GitHub, or a token.** Log in with GitHub's device flow, as GitHub CLI does, or with a personal access token. The browser keeps the token in memory only, and a loopback-only local server forwards an allowlist of routes to `api.github.com`.
- **Comfortable to use.** It has light and dark themes and GitHub's fonts, and installs as a progressive web app.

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

Open <http://127.0.0.1:4173>, then choose **Login with GitHub** or **Login with a token**. Or, with Node.js 22.12 or later:

```sh
npm install
npm run dev
```

Then open <http://127.0.0.1:5173>. See the [user guide](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/User-guide) for token permissions.
