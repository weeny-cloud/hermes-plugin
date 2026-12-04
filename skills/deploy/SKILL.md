---
name: deploy
description: Deploy and operate apps on the user's Weeny Cloud Linux server through the Weeny MCP connection.
---

# Deploy with Weeny Cloud

Use the Weeny MCP tools only for the signed-in user's Weeny workspace. Start
with `workspace` to find the server, deployed apps, and their URLs. If the tools
are missing, direct the user to the browser sign-in instructions in the plugin
README. If there is no server, use the options returned by `workspace` and have
the user choose before creating one.

For a new app, build in `/workspace/<name>` on the Weeny server. For an existing
app, find its source and current deployment before changing it. Use the server's
`weeny help deploy` to confirm build and startup options, and keep persistent
data in the app's `WEENY_DATA_DIR`. Follow the account's requested visibility
when exposing a route. Check the running deployment and report its actual HTTPS
URL and whether it is public or private.

The Weeny `shell` tool runs commands as root on the user's server. Keep commands
scoped to the requested app. When a shell call returns a background job ID,
poll it with `check_job` instead of resubmitting it. Respect Hermes' approval
prompts and Weeny's confirmation requirements for destructive server operations
and billing choices. Never place credentials in chat, source, or tool output.
