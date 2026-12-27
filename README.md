# Cortality for Cursor

Ask Cursor about your website's conversion findings, the fixes Cortality proposed, and their measured before-and-after results.

## Connect

1. Install the plugin from the Cursor marketplace.
2. The first time Cursor uses a Cortality tool, it opens Cortality's sign-in. Sign in, choose the site, and choose **Allow**.

There's no API key to copy. Cursor connects to `https://api.cortality.com/v1/mcp` and signs in with OAuth.

You need a Cortality account on a plan that includes MCP. Disconnect any time in Cortality under **Settings → AI apps**.

## Tools

| Tool | What it returns |
|---|---|
| `get_findings` | A week's findings for the site, in priority order, with the numbers behind each |
| `explain_finding` | One finding's basis, evidence and labels, and any linked fix |
| `list_fixes` | The fixes proposed for the site: status, page, device, metric, dates and verdict |
| `get_fix_result` | A shipped fix's measured before and after |

All four are read-only. Cortality never changes your website.

## Try

- "What are this week's top conversion findings for my site?"
- "Which fixes shipped, and what were their measured results?"
- "Explain the biggest finding and the evidence behind it."

## Links

- Docs: https://www.cortality.com/mcp/
- Support: https://www.cortality.com/support/ or team@cortality.com
- Privacy: https://www.cortality.com/privacy/
- Terms: https://www.cortality.com/terms/
