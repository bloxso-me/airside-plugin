# Airside for Claude Code

Cloud machines for Claude. [Airside](https://airside.sh) gives Claude fresh Debian Linux machines that it drives over MCP: clone a GitHub repository, run installs, builds and test suites on 2 or 4 vCPUs, then push and open a pull request. Use one whenever a task needs a clean machine or more CPU and memory than your laptop.

This plugin connects Claude Code to the Airside MCP server at `https://airside.sh/mcp`. The server sends its own instructions, so Claude knows what the tools are for as soon as it connects.

## Getting started

After you install the plugin, Claude Code lists the Airside server as needing sign-in. Authenticate it from Claude Code's MCP server menu and sign in with GitHub in the browser. New accounts get a launch credit; see [airside.sh](https://airside.sh) for prices.

Claude Code asks before each Airside tool call, as it does for any MCP server; answer the prompts as they come.

To let Airside clone private repositories, push branches and open pull requests, install the Airside GitHub App on the repositories you want it to reach; the dashboard at [airside.sh](https://airside.sh) links to it after you sign in.

## What it runs, sends and fetches

- The plugin runs nothing on your machine.
- Claude Code connects to `https://airside.sh/mcp` over HTTPS and signs in with OAuth (GitHub sign-in). Every Airside tool call Claude makes goes there: the commands it runs, the files it reads and writes in an environment, and the repositories it clones.
- Environments are billed per second while open and close on their own after 30 idle minutes and 8 hours in total.

What Airside stores and for how long: [privacy policy](https://airside.sh/privacy). Terms: [airside.sh/terms](https://airside.sh/terms). Help: [airside.sh/support](https://airside.sh/support) or support@airside.sh.

## License

[MIT](LICENSE)
