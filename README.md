# OpenNeux for Cursor

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-openneux-openneux-cursor-plugin-d9018731/badge.svg)](https://www.tensorblock.co/mcp/servers/github-openneux-openneux-cursor-plugin-d9018731)

Search the OpenNeux library from inside Cursor, without opening ten browser tabs.

OpenNeux is one library for the assets builders usually hunt across many sites:

- **5,178 UI components** with live previews — 126 are free
- **86 website templates** — 6 are free
- Illustration packs and icon packs
- A free GitHub repository catalog that stays free

## What this plugin does

This plugin connects Cursor to the hosted OpenNeux MCP server at
`https://mcp.openneux.tech/mcp`. Once installed, ask Cursor in plain words, for
example: "find me a pricing section", "show a dark hero component", or
"find business illustrations". Cursor searches the library and returns names,
prices, preview links and page links.

## Free and paid, honestly

- **Searching is free and needs no key.** No account, no card.
- Fetching a component's code uses a free OpenNeux account and an API key from
  your dashboard. Every account gets **2 free component unlocks a day**
  (reset at midnight Pakistan time), and the 126 free components never use
  that allowance.
- Paid components and templates need a plan or purchase. Payments are not
  open yet, so today the free start is: 126 free components, 6 free
  templates, and 2 free unlocks a day.

## Adding your API key (for code fetch)

1. Create a free account at https://openneux.tech and open your dashboard MCP
   page to create an API key. The key is shown once — keep it private and
   never commit it to a repository.
2. In Cursor, open Settings, then MCP, select the `openneux` server and add
   the header `Authorization: Bearer YOUR_KEY`, or follow the setup guide at
   https://openneux.tech/mcp for your editor.

Searching works without this step. The key only unlocks code fetching under
your account allowance.

## Licence

This plugin repository is MIT licensed (see `LICENSE`). Library assets are
covered by the OpenNeux licence: personal, client and commercial use;
reselling or sharing the asset files is not allowed.

## Links

- Website: https://openneux.tech
- MCP guide: https://openneux.tech/mcp
- Components: https://openneux.tech/library/components
- Support: support@openneux.tech
