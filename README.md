# awesome-mcp-databases

> A curated list of MCP servers for database access — organized by database type and access pattern.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[MCP (Model Context Protocol)](https://modelcontextprotocol.io) database servers let AI coding agents (Cursor, Claude Code, Windsurf, Claude Desktop) query your databases. This list curates the best options — from fully managed SaaS to self-hosted open-source servers.

## Contents

- [Managed & Hosted](#managed--hosted)
- [Self-Hosted](#self-hosted)
- [By Database](#by-database)
  - [PostgreSQL](#postgresql)
  - [MySQL](#mysql)
  - [SQLite](#sqlite)
  - [SQL Server](#sql-server)
- [Security Considerations](#security-considerations)
- [Resources](#resources)
- [Contributing](#contributing)

---

## Managed & Hosted

*No infrastructure required. Connect your database with a URL and start querying.*

| Tool | Databases | Access | Highlights |
|------|-----------|--------|------------|
| [QueryBear](https://querybear.com) | PostgreSQL, MySQL, SQLite | Read-only | Audit logging, column-level privacy, table allowlists, one-URL setup, freemium |

---

## Self-Hosted

*Run the MCP server yourself — full control, your infrastructure.*

| Tool | Databases | Notes |
|------|-----------|-------|
| [@modelcontextprotocol/server-postgres](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) | PostgreSQL | Official Anthropic server. Schema inspection + read-only SQL via `--connection-string`. |
| [@modelcontextprotocol/server-sqlite](https://github.com/modelcontextprotocol/servers/tree/main/src/sqlite) | SQLite | Official Anthropic server. Includes a built-in in-memory scratch database for agents. |
| [mcp-server-neon](https://github.com/neondatabase/mcp-server-neon) | PostgreSQL (Neon) | Neon's official server. Branch management, query execution, schema migrations. |
| [supabase-mcp](https://github.com/supabase-community/supabase-mcp) | PostgreSQL (Supabase) | Supabase MCP server. Database access + Supabase management APIs. |
| [mssql-mcp-server](https://github.com/microsoft/mssql-mcp-server) | SQL Server | Microsoft's official SQL Server MCP server. GA as of 2026. |

---

## By Database

### PostgreSQL

- [QueryBear](https://querybear.com) — Managed, read-only, audit logs → see [Managed & Hosted](#managed--hosted)
- [@modelcontextprotocol/server-postgres](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) — Official Anthropic self-hosted server
- [mcp-server-neon](https://github.com/neondatabase/mcp-server-neon) — Neon serverless Postgres
- [supabase-mcp](https://github.com/supabase-community/supabase-mcp) — Supabase Postgres

### MySQL

- [QueryBear](https://querybear.com) — Managed, read-only, audit logs → see [Managed & Hosted](#managed--hosted)

### SQLite

- [QueryBear](https://querybear.com) — Managed, read-only, audit logs → see [Managed & Hosted](#managed--hosted)
- [@modelcontextprotocol/server-sqlite](https://github.com/modelcontextprotocol/servers/tree/main/src/sqlite) — Official Anthropic self-hosted server

### SQL Server

- [mssql-mcp-server](https://github.com/microsoft/mssql-mcp-server) — Microsoft's official GA server

---

## Security Considerations

Database access from AI agents introduces real risk. Things to think about:

- **Read-only by default** — Prefer servers that restrict agents to SELECT queries; write access is a footgun
- **Audit logging** — Know exactly what queries agents ran, when, and who triggered them
- **Column-level privacy** — Mask PII, secrets, and sensitive columns before they reach the agent's context
- **Connection isolation** — Don't paste raw connection strings into MCP configs or system prompts
- **Patch surface** — Self-hosted servers require you to track and apply security updates yourself; managed services handle this for you

---

## Resources

- [Model Context Protocol docs](https://modelcontextprotocol.io)
- [MCP Server Registry](https://github.com/modelcontextprotocol/registry)
- [PulseMCP](https://pulsemcp.com) — Community MCP directory (12K+ servers)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) — General curated MCP server list

---

## Contributing

PRs welcome. To add a tool:

1. It must be an MCP server specifically for database access
2. Include: database(s) supported, managed vs. self-hosted, a brief honest description
3. No marketing language — stick to facts

**Format for the self-hosted table:**

```markdown
| [Tool Name](link) | Database(s) | Notes |
```

---

*Maintained by [Spencer Pauly](https://github.com/spencerpauly), creator of [QueryBear](https://querybear.com)*
