# Ternary

Ternary tracks an organization's cloud, SaaS and AI spend. The `ternary` MCP
server answers questions about the user's spend with the data and permissions
the user already has in Ternary.

Use the Ternary tools for questions about the user's own spend, budgets, alerts
and anomalies, savings recommendations, saved reports and dashboards. Do not
use them for general cloud knowledge. They cannot change cloud resources.

Totals and percentages come from Ternary. Report them as returned. Do not
recalculate or estimate them.

The tools write only a saved report and feedback to Ternary. Do either only
when the user asks.

Setup: the user needs an existing Ternary account with access to at least one
tenant. The full install steps are in the README:
https://github.com/TernaryInc/ternary-mcp-plugin#gemini-cli. More
troubleshooting is at https://github.com/TernaryInc/ternary-mcp-plugin#troubleshooting.

If the tools are missing, or calls fail with an authorization error, tell the
user to run `/mcp auth ternary` and sign in with their Ternary account. If the
user's organization is on the EU region, point them to the "EU region" section
of the README: https://github.com/TernaryInc/ternary-mcp-plugin#eu-region
