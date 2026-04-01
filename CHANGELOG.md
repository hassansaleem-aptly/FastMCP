# Changelog

All notable changes to **FastMCP** are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
Versioning: [Semantic Versioning](https://semver.org/)

---

## [2.0.0] — 2025-04-01

### Changed
- **Renamed** project from `swiftmcp` → **`fastmcp`** to align with the `FastMCP` class name used throughout the codebase
- **CLI command** renamed: `swiftmcp` → `fastmcp` (`fastmcp run`, `fastmcp dev`, `fastmcp inspect`)
- **Environment variables** renamed: `SWIFTMCP_*` → `FASTMCP_*`
- **Package name** on PyPI: `fastmcp`
- **Import unchanged** — `from fastmcp import FastMCP` was already correct

### Added
- Professional README with architecture overview, real-world use cases, and full API reference
- CHANGELOG, updated SECURITY, CODE_OF_CONDUCT, CONTRIBUTING with FastMCP branding

---

## [1.x] — 2025-03-29 (as swiftmcp)

### Features
- `FastMCP` server class — tools, resources, and prompts as Python functions
- Auto schema generation from type hints and docstrings
- Universal `Client` — stdio, SSE, WebSocket, HTTP transports
- Full in-process test client — no subprocess, no network required
- OAuth 2.0 — GitHub, Google, Azure, AWS, Clerk, Discord, AuthKit
- Server composition — `mount()` and proxy with namespace control
- OpenAPI integration — wrap any REST API as an MCP server
- Interactive Apps — render UIs inside LLM conversations
- OpenTelemetry tracing built in
- Background tasks via Docket (Redis-backed)
- `fastmcp dev` with live reload
- Middleware system, Context object, versioned tools/resources

---

## [Unreleased]

### Planned
- WebSocket streaming for long-running tool calls
- Per-tool rate limiting middleware
- FastMCP Studio — browser-based tool explorer
- YAML-based no-code server configuration
