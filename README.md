# Weeny Cloud for Hermes Agent

Deploy and operate apps on a persistent Linux server with Hermes Agent. This
plugin includes a deployment skill and a connection to Weeny's hosted MCP
server. Weeny provides HTTPS routes, private links, logs, and off-machine
backups. You need a Weeny account.

## Install and connect

Use Hermes Agent 0.23.6 or newer.

```sh
hermes plugins install https://github.com/weeny-cloud/hermes-plugin --enable
```

Add the Weeny entry under `mcp_servers` in the active Hermes profile's
`config.yaml`. Keep any other servers already there.

```yaml
mcp_servers:
  weeny:
    url: https://weeny.cloud/mcp
    auth: oauth
    trust: untrusted
    oauth:
      cimd: false
```

Run `hermes mcp login weeny` and complete the sign-in and authorization in your
browser. Weeny uses dynamic client registration with OAuth PKCE. Use
`hermes mcp test weeny` to check the connection, then start a new session or run
`/reload mcp`. Ask Hermes to show your Weeny workspace, or to deploy an app on
your Weeny server.

The portable manifest declares the server, but Hermes needs the native entry
above to enable OAuth. Keep the name `weeny` so that entry replaces the
unauthenticated connection bundled with the plugin.

## What it accesses

All MCP calls go to `https://weeny.cloud/mcp`. Weeny receives the tool arguments
that Hermes sends, which can include shell commands, source snippets, app data,
and deployment settings. Results such as workspace metadata, URLs, logs, and
command output are visible to Hermes and may enter the model's context.

The signed-in connection can act on the account's servers and apps, including
running a root shell, deploying apps, and changing or deleting resources.
Hermes uses the `untrusted` setting to prompt for tool calls and block unattended
calls. Weeny also requires explicit confirmation for disruptive server actions
and checkout preparation. The billing tool returns links for the user to open.

Hermes handles and stores its OAuth tokens. This package has no executables,
runtime dependencies, credential access, background tasks, or telemetry of its
own. The remote tool inventory is served by Weeny and can change independently
of the plugin's pinned source.

[Weeny Cloud documentation](https://weeny.cloud/docs)
