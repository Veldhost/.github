# veldhost

**Web hosting, a SQL data warehouse and AI-agent access in one account, run entirely in the EU.**

veldhost is a managed web hosting company based in Enschede, the Netherlands, for small and medium businesses, agencies and developers. Sites, domains, DNS, business email, backups, staging and monitoring are looked after in one place, under the GDPR, with no US cloud, CDN or DNS provider in the path.

[Website](https://veldhost.eu) · [Hosting](https://veldhost.eu/webhosting) · [Data](https://veldhost.eu/data) · [AI & agents](https://veldhost.eu/ai) · [Pricing](https://veldhost.eu/plans) · [Docs](https://veldhost.eu/docs) · [Blog](https://veldhost.eu/blog) · [Roadmap](https://veldhost.eu/roadmap)

## Build on veldhost

Everything in the dashboard is also available to your scripts, CI and agents, with the same permissions and the same audit log.

| | |
|---|---|
| **MCP server** | `https://veldhost.eu/mcp` (remote, Streamable HTTP, OAuth 2.1 with PKCE). Compact endpoint for coding agents: `https://veldhost.eu/mcp/agent`. Listed in the official MCP Registry as `eu.veldhost/veldhost`. |
| **Connect an assistant** | [Guide for Claude, ChatGPT, Cursor and other MCP clients](https://veldhost.eu/docs/connect-ai-assistant) · [tool reference](https://veldhost.eu/docs/mcp-tools.md) · [prompt library](https://veldhost.eu/ai/prompts) |
| **REST API** | [API reference](https://veldhost.eu/docs/api-reference) · [OpenAPI spec](https://veldhost.eu/api/v1/openapi.json) |
| **For answer engines** | [llms.txt](https://veldhost.eu/llms.txt) |

Your agent can check health and logs, deploy from git and roll back, manage DNS and cron, and, with the opt-in data scope, run read-only SQL and build pipelines and dashboards. Anything that costs money or cannot be undone waits for a person's approval.

## Open source

- [**veldhost-php**](https://github.com/Veldhost/veldhost-php): the PHP SDK for the veldhost API. `composer require veldhost/sdk`
- [**veldhost-js**](https://github.com/Veldhost/veldhost-js): the TypeScript SDK for the veldhost API. `npm install @veldhost/sdk`
- [**deploy-action**](https://github.com/Veldhost/deploy-action): deploy a site from a GitHub workflow and wait for the result.
- [**warehouse-examples**](https://github.com/Veldhost/warehouse-examples): SQL pipelines, a nightly job and a dashboard for the data warehouse.
- [**mcp-examples**](https://github.com/Veldhost/mcp-examples): settings and prompts to connect Claude, ChatGPT, Cursor and other assistants.
- [**veld-monitor-controls**](https://github.com/Veldhost/veld-monitor-controls): native brightness and display controls for external monitors in GNOME Quick Settings. Also on [GNOME Extensions](https://extensions.gnome.org/extension/11468/veld-monitor-controls/).

More on [veldhost.eu/open-source](https://veldhost.eu/open-source).

## Contact

- Questions: [info@veldhost.eu](mailto:info@veldhost.eu)
- Security reports: [security@veldhost.eu](mailto:security@veldhost.eu) ([security.txt](https://veldhost.eu/.well-known/security.txt))
- Product news: [veldhost.eu/updates](https://veldhost.eu/updates)
