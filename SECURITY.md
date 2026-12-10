# Security policy

This repository holds the configuration for the Switchboard plugin for Cursor: a plugin manifest and an MCP server entry that points at Switchboard's hosted endpoint. It contains no code that runs on your computer. The Switchboard service is operated by Anywhere Intelligence Inc.

## Reporting a vulnerability

Email **security@anywhereintelligence.ai** with:

- what you found, and where (this repository, the plugin's behavior in Cursor, or the Switchboard service at `https://switchboard.anywhereintelligence.ai/mcp`);
- the steps to reproduce it;
- what you expected and what happened instead.

Please don't open a public GitHub issue for a security problem, and don't include secrets, tokens or other people's data in your report.

We'll reply to your report.

## Scope

In scope:

- this repository's files;
- the Switchboard MCP endpoint and its sign-in (OAuth) flow;
- anything that lets one person's agent read, send or allow something on behalf of another person.

Out of scope: Cursor itself, your AI model provider, and your own computer's setup. Please report those to their owners.

## Supported versions

Only the latest version of this plugin is supported. The plugin always connects to the current Switchboard service, so there are no older server versions to patch.
