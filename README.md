# Airside for Claude Code

Cloud environments for your agents. [Airside](https://airside.sh) gives Claude fresh Debian Linux machines that it drives over MCP: clone a GitHub repository, run installs, builds and test suites on 2 or 4 vCPUs, then push and open a pull request. Use one whenever a task needs a clean machine or more CPU and memory than your laptop, or fan a big task out across subagents, each with its own environment and its own pull request.

This plugin bundles two things:

- **The Airside MCP server**, `https://airside.sh/mcp` (`.mcp.json`). The server sends its own instructions, so Claude knows what the tools are for as soon as it connects.
- **The `airside-fan-out` skill** (`skills/airside-fan-out/SKILL.md`). When you ask Claude to fan a task out, run its parts in parallel or open one pull request per part, it splits the task, gives each part a subagent with a local git worktree and an Airside environment, and reports one pull request per part.

## Install

In Claude Code:

```sh
claude plugin marketplace add bloxso-me/airside-plugin
claude plugin install airside-sh@airside
```

Then run `/mcp`, choose **plugin:airside-sh:airside**, select **Authenticate** and sign in with GitHub in the browser. New accounts get a launch credit; see [airside.sh](https://airside.sh) for prices.

If you already added the server with `claude mcp add ... airside https://airside.sh/mcp`, remove that copy (`claude mcp remove airside`) so Claude Code does not connect twice. If you installed the skill by hand, remove `~/.claude/skills/airside-fan-out` too.

Claude Code asks before each Airside tool call, as it does for any MCP server; answer the prompts as they come. A fan-out's subagents can run in the background, where nobody sees a prompt, so for a fan-out to run unattended you can allow the eight tools it uses, and only those, in `~/.claude/settings.json`:

```json
{ "permissions": { "allow": [
    "mcp__plugin_airside-sh_airside__env_open",
    "mcp__plugin_airside-sh_airside__git_clone",
    "mcp__plugin_airside-sh_airside__env_exec",
    "mcp__plugin_airside-sh_airside__env_start",
    "mcp__plugin_airside-sh_airside__env_job",
    "mcp__plugin_airside-sh_airside__env_sync",
    "mcp__plugin_airside-sh_airside__env_list",
    "mcp__plugin_airside-sh_airside__env_close"
] } }
```

The subagents also run `git push` and `gh pr create` on your machine; those follow your own settings for the Bash tool.

To let Airside push branches and open pull requests, install the Airside GitHub App on the repositories you want it to reach; the dashboard at [airside.sh](https://airside.sh) links to it after you sign in.

## What it runs, sends and fetches

- The plugin runs nothing on your machine. It has no hooks, scripts or packages.
- Claude Code connects to `https://airside.sh/mcp` over HTTPS and signs in with OAuth (GitHub sign-in). Every tool call Claude makes goes there: the commands it runs, the files it reads and writes in an environment, and the repositories it clones.
- When the fan-out skill syncs a local worktree to an environment, Claude pushes a snapshot commit with your own `git` to a hidden ref, `refs/airside/<env_id>`, in your GitHub repository, and the environment checks it out from GitHub. Closing the environment deletes the ref. Branches and pull requests go to GitHub with your own `git` and `gh`.
- Environments are billed per second while open and close on their own after 30 idle minutes and 8 hours in total.

What Airside stores and for how long: [privacy policy](https://airside.sh/privacy). Terms: [airside.sh/terms](https://airside.sh/terms). Help: [airside.sh/support](https://airside.sh/support) or support@airside.sh.

## Updates

This repository is published from Airside's main repository. Raise `version` in `.claude-plugin/plugin.json` with every change; `claude plugin marketplace update airside` then picks it up.

## License

[MIT](LICENSE)
