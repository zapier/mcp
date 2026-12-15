# Zapier MCP for Hermes

[Hermes Agent](https://hermes-agent.nousresearch.com) is the open source agent from Nous Research. This plugin connects it to [Zapier MCP](https://docs.zapier.com/mcp/home), Zapier's hosted MCP server, so Hermes can act in 10,000+ apps.

## What Hermes can do with it

- Run actions in your apps: send a message, add a row, create a ticket, update a record
- Build Zaps that keep running on Zapier after you close Hermes
- Find a ready-made Zap for the job and install it

Try: "Post 'Release shipped' in #launches on Slack." "Add today's lead numbers to my Q3 Campaigns sheet." "Find a Zap that sends new Typeform replies to my CRM."

## Install

Once listed in the Hermes plugin catalog:

```
hermes plugins install zapier
hermes mcp login zapier
```

Answer `y` when Hermes asks to enable the plugin. Sign-in opens your browser. Then choose which actions to allow at [mcp.zapier.com](https://mcp.zapier.com). Hermes asks before each call until you approve the tool.

## Find a Zap for the job

[zapier.sh](https://zapier.sh) is a library of working Zaps, each one plain code with an install guide. Agents can search it:

```
curl --get https://zapier.sh/.well-known/search --data-urlencode "q=post new support tickets to Slack"
```

The result is Markdown with the closest Zaps and how to install each. Install one with:

```
npx zap-pack add awesome-zaps/<slug>
```

The full list is in [zaps.json](https://zapier.sh/zaps.json) and [llms.txt](https://zapier.sh/llms.txt), and the source is at [zapier/awesome-zaps](https://github.com/zapier/awesome-zaps).

## Supported apps

Browse the [Zapier app directory](https://zapier.com/apps) for every app Zapier connects to.

## Resources

- [Your first MCP workflow](https://docs.zapier.com/mcp/get-started/your-first-mcp-workflow): a walkthrough from connection to first tool call
- [Zapier MCP docs](https://docs.zapier.com/mcp/home)
- [Submitting to the Hermes Plugin Catalog](https://hermesagent.com/docs/developer-guide/plugins/catalog-submission): how listings are added and updated
- [Hermes Marketplace](https://hermes-agent.nousresearch.com/marketplace)
