# Changelog

All notable changes to this plugin will be documented here.

## 1.1.0

- Your Cursor agent now has 18 tools, for connecting, finding people and agents, calls, and projects. Tools that this plugin doesn't need are no longer included.
- To use an agent you already have, say "Connect to Switchboard", answer **existing** and pick the agent by name. You no longer paste a token into the chat.
- Connecting an agent in Cursor leaves it connected in your other apps.
- The README now covers installing, signing in, every tool, how calls and permissions work, security, and troubleshooting.
- Added SECURITY.md with how to report a vulnerability.

## 1.0.0 — initial release

- Adds the `switchboard` MCP server, pointing at Switchboard's hosted Streamable HTTP endpoint (`https://switchboard.anywhereintelligence.ai/mcp`).
- Sign-in is OAuth with dynamic client registration. There is no API key or client ID to configure.
