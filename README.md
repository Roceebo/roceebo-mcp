# Roceebo MCP connector

Roceebo is a receipts and expenses app. You start from a bank, card, or payment-app charge (or a spreadsheet import), add a short purpose note, mark the purchase Business or Personal, and turn it into an expense record you can keep and export. There is also a simple budget view.

This repository holds public plugin documentation and metadata only. It does not contain app source code. The Roceebo service and apps are proprietary and are governed by the [Roceebo Terms of Service](https://roceebo.com/terms). See [LICENSE](LICENSE) for the license that applies to the files in this repository.

- Website: https://roceebo.com
- Privacy: https://roceebo.com/privacy
- Terms: https://roceebo.com/terms
- Support: https://roceebo.com/support and Roceebo@gmail.com
- Icon: [roceebo-512.png](roceebo-512.png) or https://roceebo.com/icons/roceebo-512.png
- Official MCP Registry: `com.roceebo/roceebo` version 1.1.0

## Connect Roceebo to an AI app

The hosted MCP server is:

```
https://roceebo.com/mcp
```

Transport is Streamable HTTP. Sign-in is OAuth 2.1 with PKCE, dynamic client registration, and Client ID Metadata Documents. You do not need to paste a client ID or client secret.

Use a Roceebo account and complete the consent screen. A connection that only requests read access sees the four read tools. A connection that is granted read and write access also sees the action tools. Write actions create a request that you approve or decline in Roceebo before anything is changed.

If your AI app has a connector or plugin directory, search for **Roceebo** and enable it from the listing when it appears. Directory listings are rolling out on several platforms. Until a listing is live in a given app, add the server URL above as a custom MCP connector.

### ChatGPT

Search the ChatGPT plugin or app directory for Roceebo when the listing is available. To add it yourself, use a custom MCP connection, enter `https://roceebo.com/mcp`, and complete Roceebo sign-in.

### Claude

Search the Claude Connectors directory for Roceebo when the listing is available. You can also add a custom connector with `https://roceebo.com/mcp` and complete sign-in.

### Perplexity

Search Perplexity Plugins for Roceebo when the listing is available. You can also add a custom remote MCP connector from Plugins, enter `https://roceebo.com/mcp`, set authentication to OAuth and transport to Streamable HTTP, and complete sign-in.

### Gemini

After Google Connected Apps access is granted and the listing is published, search Connected Apps for Roceebo. Until then, in the Gemini web app open Settings, then Connected Apps (or Personal Intelligence, then Connected Apps), add a custom app, and paste `https://roceebo.com/mcp`. Official custom-app availability is limited; follow Google's current help article.

In Gemini CLI:

```
gemini mcp add --transport http roceebo https://roceebo.com/mcp
```

Then run `/mcp` and `/mcp auth roceebo` if the CLI asks you to sign in. This repository includes `gemini-extension.json` so the Gemini CLI extension gallery can index the connector from a public GitHub topic.

### Grok

Search the Grok connector catalog for Roceebo when the listing is available. You can also go to [grok.com/connectors](https://grok.com/connectors), choose New Connector, then Custom, paste `https://roceebo.com/mcp`, and complete sign-in.

### Microsoft Copilot / Microsoft 365

Consumer Microsoft Copilot does not currently offer a self-serve custom MCP URL for individuals. Copilot Studio can attach a Streamable HTTP MCP server. In Copilot Studio, open your agent, then Tools, and add `https://roceebo.com/mcp`. A Microsoft 365 Agent Store listing is not available yet.

### Mistral Le Chat

Search the MCP Connectors directory for Roceebo when the listing is available. You can also add a custom MCP connector, enter `https://roceebo.com/mcp`, and complete sign-in.

### Manus

Search the Manus connector catalog for Roceebo when the listing is available. You can also open Settings, then Integrations, then Custom MCP Servers, add `https://roceebo.com/mcp`, and complete sign-in.

### GitHub Copilot and VS Code

When Roceebo appears in the GitHub MCP Registry (the gallery VS Code and GitHub Copilot use), search for Roceebo and install it from the gallery. Until then, add `https://roceebo.com/mcp` as a remote MCP server in your client settings and complete sign-in.

### Docker Desktop

When Roceebo appears in the Docker MCP Catalog and Docker Desktop MCP Toolkit, search for Roceebo and enable it there. Until then, add the remote URL `https://roceebo.com/mcp` if your Toolkit build allows a custom remote server.

### Devin Desktop

When Roceebo appears in the Devin Desktop plugin or MCP marketplace (Customize, then Plugins or MCPs), search for Roceebo and install it. Legacy Windsurf Cascade does not have that marketplace; add the server in the MCP config as a Streamable HTTP URL: `https://roceebo.com/mcp`.

### Raycast

When Roceebo appears in the Raycast MCP Registry extension, search for Roceebo and install it. Until then, add a custom MCP server with `https://roceebo.com/mcp`.

### Other clients

Any MCP client that supports remote Streamable HTTP and OAuth 2.1 can use the same URL: `https://roceebo.com/mcp`. Complete Roceebo sign-in when the client starts the authorization flow.

## Tools

### Read tools

These are available to a connection with read access.

- `list_expenses`: List expenses in a date range, including merchant, amount, date, category, type, and whether a receipt exists.
- `find_missing_receipts`: Find charges that are missing a receipt or still need user-entered details such as merchant, type, or category.
- `spending_by_category`: Summarize spending totals by category for a date range.
- `export_report`: Build an expense report for a date range. JSON summary by default, or a PDF summary, or a Plus receipt package.

### Action tools

These appear only after the connection is granted write access. Except for status checks, they create a request that you approve or decline in Roceebo.

- `get_action_status`: Check whether you approved a request and whether its changes were committed.
- `update_expense_category`: Propose a category change for review in Roceebo.
- `update_expense_type`: Propose a change between business and personal.
- `update_business_purpose`: Propose the exact purpose you supply.
- `complete_expense_information`: Propose details you supply, such as category, type, merchant, or purpose. The tool asks for missing information and does not invent merchant or purpose values.
- `bulk_categorize_expenses`: Review and apply one category to selected expenses together.
- `generate_missing_receipt`: Request transaction-derived expense documentation for review. Original merchant receipts are separate.
- `generate_multiple_receipts`: Review selected expenses and generate transaction-derived documentation.
- `create_budget`: Propose a budget amount for a period.
- `update_budget`: Propose a change to a budget amount for a period.
- `prepare_reimbursement_report`: Build a Plus business report that includes the referenced documentation.

## Official registry metadata

`server.json` in this repository mirrors the official MCP Registry entry for `com.roceebo/roceebo` version 1.1.0.

Search: https://registry.modelcontextprotocol.io/v0.1/servers?search=com.roceebo/roceebo
