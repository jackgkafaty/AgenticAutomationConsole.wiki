The Agentic Automation Console is a local web app for managing [GitHub Copilot agent automations](https://docs.github.com/en/enterprise-cloud@latest/rest/agent-automations/agent-automations?apiVersion=2026-03-10) across every repository in an organization. It covers three jobs:

- **Create.** Configure an automation once, then deploy it to one repository or thousands.
- **Edit.** Change any agent automation the API returns for the organization.
- **Delete.** Remove one automation from every repository that has it.

## Pages

| Page | What it covers |
| --- | --- |
| [What the app does](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/What-the-app-does) | Every screen and flow (connect, create and mass-deploy, edit, delete) and the safety checks around each write |
| [API reference](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/API-reference) | Every GitHub REST endpoint the app calls, why and where it calls it, the token permission each needs, and a direct link to GitHub's documentation |
| [Architecture](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Architecture) | How the browser app, the local API companion, and GitHub fit together, including pagination, rate limiting, retries, and security |
| [User guide](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/User-guide) | Tokens, running the app, step-by-step walkthroughs, and troubleshooting |
| [Development](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/Development) | Project layout, scripts, tests, conventions, and how to add a new endpoint |

## At a glance

- **Live data only.** Everything on screen comes from the GitHub REST API, version `2026-03-10`. The agent automation endpoints are in public preview.
- **Built for scale.** One paginated request lists every automation you created across all repositories. Optional full checks list each repository in parallel, throttled to stay within GitHub's rate limits.
- **Careful writes.** Writes run one repository at a time. Each repository is checked again right before its write, and every result is reported per repository.
- **Your token stays on your computer.** The browser keeps it in memory only, and a loopback-only companion forwards an allowlist of routes to `api.github.com`.
- **Comfortable to use.** It has light and dark themes and GitHub's fonts, and installs as a progressive web app.

```mermaid
flowchart LR
  user([You]) --> app["Browser app<br/>React + TypeScript"]
  app -- "same-origin /api/github/*" --> companion["API companion<br/>127.0.0.1 only"]
  companion -- "HTTPS, X-GitHub-Api-Version: 2026-03-10" --> github[("api.github.com")]
```

## Quick start

```sh
npm install
npm run dev
```

Open <http://127.0.0.1:5173>, enter the organization name or URL, then a token. See the [user guide](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/User-guide) for token permissions.

Or use the hosted copy at <https://jackgkafaty.github.io/AgenticAutomation_CLI/> while `npm run local` runs on your computer. See [Use the hosted copy](https://github.com/jackgkafaty/AgenticAutomation_CLI/wiki/User-guide#use-the-hosted-copy).
