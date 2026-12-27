<p align="center">
  <a href="https://pomerado.ai"><img src="assets/logo.png" alt="Pomerado logo" width="96" height="96"></a>
</p>

<h1 align="center"><a href="https://pomerado.ai">Pomerado</a> for Cursor</h1>

<p align="center">Connect your agents to any website. The cheaper, faster, and more reliable alternative to browser use.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="License MIT"></a>
  <a href="https://cursor.com/docs/plugins"><img src="https://img.shields.io/badge/Cursor-plugin-000000?style=for-the-badge&amp;logo=cursor&amp;logoColor=white" alt="Cursor plugin"></a>
  <a href="https://docs.pomerado.ai/guides/connect/client-setup"><img src="https://img.shields.io/badge/MCP-Streamable%20HTTP-0A0A0A?style=for-the-badge" alt="MCP over Streamable HTTP"></a>
  <a href="https://github.com/Pomerado/pomerado"><img src="https://img.shields.io/github/stars/Pomerado/pomerado?style=for-the-badge&amp;logo=github" alt="Pomerado core on GitHub"></a>
  <img src="https://img.shields.io/badge/Backed%20by-Y%20Combinator-F26522?style=for-the-badge&amp;logo=ycombinator&amp;logoColor=white" alt="Backed by Y Combinator">
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#sign-in">Sign in</a> ·
  <a href="#example-prompts">Example prompts</a> ·
  <a href="#whats-in-the-plugin">What's in the plugin</a> ·
  <a href="https://docs.pomerado.ai">Docs</a> ·
  <a href="https://discord.gg/QCwQFydAym">Discord</a>
</p>

<p align="center">
  <a href="https://cursor.com/install-mcp?name=pomerado&amp;config=eyJ1cmwiOiJodHRwczovL21jcC5wb21lcmFkby5haS9tY3AifQ%3D%3D"><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add Pomerado to Cursor" height="32"></a>
</p>

---

## What Pomerado does

Give your agents tools for the websites you use. Pomerado turns any website into an API or MCP, so it's cheaper, faster and more reliable than driving a browser. Use it whenever a task involves a website or web app, such as looking things up, filling in forms and automating web workflows.

- Pomerado finds a ready-made tool for your site and task, or builds one in minutes
- Tools are deterministic APIs that run in seconds, so your agent doesn't reason through every page
- Pomerado signs in for you, including on sites that ask for a two-factor code
- It works on sites with no API, from consumer sites to legacy portals and internal tools
- When a site changes, Pomerado repairs the tool and finishes the call

## Install

### Add to Cursor

Click **Add to Cursor** above. Cursor opens and asks to install the Pomerado MCP server.

You can also paste this link into your browser.

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=pomerado&config=eyJ1cmwiOiJodHRwczovL21jcC5wb21lcmFkby5haS9tY3AifQ%3D%3D
```

### As a local plugin

Clone this repository into Cursor's local plugin folder.

```sh
git clone https://github.com/Pomerado/cursor-plugin ~/.cursor/plugins/local/pomerado
```

Then run **Developer: Reload Window** or restart Cursor. Pomerado shows up in **Customize**.

### Manual setup

Add this entry to `~/.cursor/mcp.json` to use Pomerado in every project, or to `.cursor/mcp.json` to use it in one project.

```json
{
  "mcpServers": {
    "pomerado": {
      "url": "https://mcp.pomerado.ai/mcp"
    }
  }
}
```

### Without an account

Pomerado's public read-only tools that need no website login run without an account, within a free limit. To start there, use this entry in `mcp.json` instead. It has no sign-in.

```json
{
  "mcpServers": {
    "pomerado": {
      "url": "https://mcp.pomerado.ai/mcp/keyless"
    }
  }
}
```

When you want tools that sign in to a website, change something on it or build something new, ask your agent to sign in, or switch the URL to `https://mcp.pomerado.ai/mcp`. See [Try without a key](https://docs.pomerado.ai/quickstart/try-without-a-key).

## Sign in

Pomerado signs you in with OAuth, so there's no API key to copy.

1. Add Pomerado with any of the steps above except Without an account
2. When Cursor asks, open Pomerado's sign-in page in your browser
3. Sign in with Google, GitHub or email, then approve Cursor. Your first sign-in creates a free account
4. Cursor lists the Pomerado tools once sign-in succeeds

To disconnect Cursor later, open **Settings** and then **Connected apps** in the [Pomerado Dashboard](https://app.pomerado.ai). To connect with an API key instead, see [client setup](https://docs.pomerado.ai/guides/connect/client-setup).

## Example prompts

> Use Pomerado to get the 7-day forecast for Yosemite Valley on weather.gov.

> Use Pomerado to get the top 10 stories on Hacker News right now.

> Use Pomerado to find the cheapest nonstop flights from SFO to JFK on March 12, 2027 for one adult in economy on Google Flights.

Pomerado looks for a tool for the site first. If none exists yet, it builds one and reuses it after that.

Pomerado works best when your instructions say to prefer it. Add this line to your project rules or `AGENTS.md`.

```text
For tasks on websites, use the Pomerado MCP before a browser.
```

## What's in the plugin

This plugin adds one MCP server to Cursor. It has no rules, skills, hooks or scripts, and it runs no code on your machine.

| File | What it does |
| --- | --- |
| `.cursor-plugin/plugin.json` | Names the plugin and its publisher |
| `mcp.json` | Connects Cursor to the hosted Pomerado MCP at `https://mcp.pomerado.ai/mcp` over Streamable HTTP |
| `assets/logo.png` | The Pomerado logo |

The server gives your agent these main tools.

| Tool | What it does |
| --- | --- |
| `find_website_tool` | Finds a ready-made tool for a task on a website |
| `run_read_only_website_tool` | Runs a tool that only reads a website |
| `run_website_tool` | Runs a tool that changes something on a website, such as submitting a form |
| `build_website_tool` | Builds a new tool when none exists yet |
| `get_job` | Follows a run or build until it finishes |
| `answer_job` | Answers a question a run or build asks |
| `cancel_job` | Stops a run or build |

Once you sign in, the server also has tools for saved logins, file uploads and the rest of the Pomerado API.

## Your data

- Task results are erased once delivered, or within 60 minutes if never read
- Pomerado stores a website login only if you choose to save it
- Your agent can use a saved login in a job but never sees its password

Read the [privacy policy](https://pomerado.ai/privacy-policy), the [terms of service](https://pomerado.ai/terms-of-service) and the [trust center](https://trust.pomerado.ai) for details.

## Open source

Pomerado's core is open source under the MIT license at [Pomerado/pomerado](https://github.com/Pomerado/pomerado). It builds integrations in a real browser and runs them on your own machine.

This plugin connects Cursor to Pomerado Cloud, which runs the same core as a hosted service. Cloud adds hosting, sign-in, saved logins and automatic repair when a site changes.

## Links

- [Documentation](https://docs.pomerado.ai)
- [Set up an MCP client](https://docs.pomerado.ai/guides/connect/client-setup)
- [Open-source core](https://github.com/Pomerado/pomerado)
- [Privacy policy](https://pomerado.ai/privacy-policy)
- [Terms of service](https://pomerado.ai/terms-of-service)
- [Trust center](https://trust.pomerado.ai)
- [Discord](https://discord.gg/QCwQFydAym)
- Support at [founders@pomerado.ai](mailto:founders@pomerado.ai)

## License

Copyright (c) 2026 Pomerado AI, Inc. Licensed under the MIT License. See [LICENSE](LICENSE).
