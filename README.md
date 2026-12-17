# SQL Sage for DBeaver

**SQL Sage for DBeaver is an AI SQL assistant you install inside DBeaver 26.1.1 or newer** (a native OSGi plugin, via a p2 update site) — ask your database in plain English and get safe, schema-aware SQL on your live connection, working with the **Claude Code** or **Codex** CLI you already use (no API key), or **Gemini** through the Antigravity CLI as a preview. It runs as part of DBeaver on your machine; it is **not** a web app or an online SQL editor.

![SQL Sage chat panel inside DBeaver — explaining a determinism bug and generating a corrected query](assets/screenshot.png)

**Latest release: [1.0.3](https://github.com/LUMASoftPL/sqlsage-dbeaver/releases/tag/v1.0.3)** (15 December 2026): sign-in buttons name the CLI they open ([announcement](https://github.com/LUMASoftPL/sqlsage-dbeaver/discussions/4)). [1.0.2](https://github.com/LUMASoftPL/sqlsage-dbeaver/releases/tag/v1.0.2): Codex uses the same database tools and safety gates as Claude and Gemini. [1.0.1](https://github.com/LUMASoftPL/sqlsage-dbeaver/releases/tag/v1.0.1): the Codex provider works again. [1.0.0](https://github.com/LUMASoftPL/sqlsage-dbeaver/releases/tag/v1.0.0): connection and Production badges in the chat header, start cards, Alt+Shift shortcuts, confirmation of every AI query on production databases that cannot enforce read-only, audit-log verification, Gemini (preview).

## Why it's different

- **No API key.** Works with the Claude Code or Codex CLI you already use (Codex on your ChatGPT plan) — no API key, no extra AI bill. SQL Sage never sees, stores or transmits a provider key or token. How it works: [Use Claude in DBeaver (and Codex)](https://sqlsagedbeaver.lumasoft.org/claude-in-dbeaver). Multi-provider: **Claude** and **Codex**, switchable in the chat panel, plus **Gemini** as a preview (via the `agy` CLI). All three use the same read-only database tools and safety gates.
- **Safe by default — for production databases.** A parser chokepoint classifies every statement before it runs: read-only SELECT executes; INSERT / UPDATE / DELETE / DDL never run without an explicit confirmation dialog showing the exact SQL. A global **kill-switch** freezes all AI-initiated execution, and a **tamper-evident (hash-chained) local audit log** makes every action provable for your security team.
- **Private.** Only your SQL and schema metadata (table/column names and types) are sent to the model — **never row values**, unless you allow result sharing in Preferences and turn it on with `/share on` for that conversation (it resets on New Chat and on restart). Apart from the model call, the plugin only checks for updates and, with a paid licence, checks that licence; both can be switched off.
- **Knows your connection.** Grounded in your live schema — tables, columns, keys, indexes — with the active connection, dialect and engine always shown. Multi-database via the DBeaver model + JDBC: PostgreSQL, MySQL/MariaDB, Oracle, SQL Server, SQLite and more; the dialect is detected from the connection.

## Install

**In DBeaver:** `Help → Install New Software…` → **Add… → Location**, paste the update site:

```
https://sqlsagedbeaver.lumasoft.org/updatesite
```

Select **SQL Sage for DBeaver → Next → accept → Finish**, then restart. Full guide: **https://sqlsagedbeaver.lumasoft.org/docs**

Also listed on the [**Eclipse Marketplace**](https://marketplace.eclipse.org/content/sql-sage-dbeaver).

- DBeaver 26.1.1 or newer (Community or PRO) · Windows only (Linux and macOS are not supported)
- Requires the `claude` or `codex` CLI (or `agy` for Gemini) installed and signed in (the panel shows sign-in status and helps you log in)
- Every install starts with a **30-day free Pro trial** (all features, no card), then stays free forever on the Free tier
- Pro from **$8/mo · $69/yr · $99 lifetime** (regional pricing in €/£/zł), billed via Paddle. Free for students and open-source maintainers on request.

The bundles are signed by **LUMA sp. z o.o.** (Certum). DBeaver only trust-signs its own jars, so you may see a "not from DBeaver Corp" prompt during install — that's expected for any third-party plugin.

## Support & feedback

- Questions & ideas: [**Discussions**](https://github.com/LUMASoftPL/sqlsage-dbeaver/discussions)
- Bugs & feature requests: [GitHub Issues](https://github.com/LUMASoftPL/sqlsage-dbeaver/issues)
- Email: support@lumasoft.pl
- Docs & website: https://sqlsagedbeaver.lumasoft.org

---

Looking for SQL Server / SSMS? See the sibling product **[SQL Sage for SSMS](https://github.com/LUMASoftPL/sqlsage)** (https://sqlsage.lumasoft.org).

SQL Sage for DBeaver is a commercial product by **Luma (LUMA sp. z o.o.)**. This repository hosts releases, docs and issue tracking; the product source is not open-source. Not affiliated with, endorsed or sponsored by Anthropic, OpenAI, Google or DBeaver Corp. Claude and Claude Code are trademarks of Anthropic, PBC; ChatGPT and Codex of OpenAI; Gemini and Antigravity of Google LLC; DBeaver of DBeaver Corp.
