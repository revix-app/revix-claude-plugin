# Revix AI for Claude Code

[Revix AI](https://www.revix.ai) reviews your pull requests and checks your dependencies for known vulnerabilities. This plugin brings those results into Claude Code, so Claude can read what is still open and fix it in your working copy.

## Install

```
/plugin marketplace add revix-app/revix-claude-plugin
/plugin install revix@revix
```

Then run `/mcp`, pick `revix` and authenticate. Your browser opens Revix, where you choose one workspace and approve what Claude may do.

You need a Revix account with at least one connected repository from GitHub, GitLab or Bitbucket.

## Use it

Ask in your own words, or run a skill:

| Skill | What it does |
| --- | --- |
| `/revix:fix-findings` | Fixes the review findings still open on your branch or on a pull request number. |
| `/revix:fix-vulnerabilities` | Upgrades the vulnerable dependencies in the repository, in one change. |

For example:

- "What did Revix find on this branch? Fix the issues."
- "Fix every critical and high vulnerability Revix reports here and run the tests."
- "Which of our repositories has the most serious open vulnerabilities?"

## What the plugin connects to

The plugin contains two skills and the address of one remote MCP server, `https://mcp.revix.ai/mcp`, which Revix runs. It has no hooks, scripts or local programs.

- **Sent to Revix:** the arguments of each Revix tool call, such as your git remote URL, a branch name or a pull request number. The plugin does not send your source files or your conversation.
- **Received from Revix:** repository names, open pull requests, review findings and dependency vulnerabilities from the workspace you chose.
- **Changes in Revix:** Claude can dismiss or reopen a vulnerability for your team. That needs a separate permission, which you approve the first time.

Sign-in uses OAuth, so there is no API key to store. To disconnect, open **AI agents** in the Revix account menu.

## Help

- [Documentation](https://www.revix.ai/docs/integrations/mcp)
- [Privacy policy](https://www.revix.ai/privacy)
- Email team@revix.ai

## License

MIT
