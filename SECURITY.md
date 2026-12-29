# Security Policy

## Scope

This repository contains documentation, skill instructions, and client plugin manifests for [Creator River](https://www.creatorriver.com). It executes no local server code; the MCP configuration connects strictly to Creator River's hosted HTTPS endpoint (`https://www.creatorriver.com/api/mcp`) and the optional CLI connects to `https://www.creatorriver.com/api/v1`.

## Authentication and Credentials

- Remote MCP clients authenticate via OAuth 2.1 with PKCE (`S256`).
- CLI clients authenticate via browser approval (`creatorriver auth login` or `npx -y creatorriver@latest auth login`) or a user-configured `CREATORRIVER_API_KEY` environment variable set outside chat.
- API keys can be inspected or revoked at any time at https://www.creatorriver.com/settings/apikeys.

## Reporting a Vulnerability

If you discover a security issue in this repository, the `creatorriver` CLI, or Creator River's MCP / API endpoints, please email **support@creatorriver.com** with reproduction details. We will acknowledge reports and coordinate remediation promptly.
