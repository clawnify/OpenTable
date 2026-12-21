<img src="readme-banner.png" alt="OpenTable preview" width="100%" />

# OpenTable: The Open-Source Clay Alternative for SaaS

[![Deploy with Clawnify](https://app.clawnify.com/deploy-button.svg)](https://app.clawnify.com/deploy?repo=clawnify/OpenTable)

Part of the [Clawnify v1 library](https://www.clawnify.com/v1/online-database?utm_source=github&utm_medium=readme&utm_campaign=OpenTable): working internal apps you add to your workspace and adapt to your business.

A flexible, multi-table data UI for building SaaS dashboards, CRM tools, and spreadsheet-like apps. Zero cloud dependencies — runs locally with SQLite.

The app is open source. Deploy it to Clawnify to use it from ChatGPT, Claude, or other MCP-compatible AI chats through the Clawnify connector.

Built with **Preact + Hono + SQLite**. Ships with a dual-mode UI: one for humans (click-to-edit, drag-to-reorder) and one for AI agents (explicit buttons, large targets).

## What Is It?

Clawnify OpenTable is a production-ready table UI framework. Think of it as an open-source Clay alternative — a data table you can self-host, customize, and embed in any SaaS product.

Unlike Clay or Airtable, this runs entirely on your own infrastructure with no API keys, no vendor lock-in, and no per-seat pricing. Create multiple tables, define custom columns, sort/filter/paginate, and export to CSV — all out of the box.

## Features

- **Multiple tables** — create, rename, delete tables with a tab-based UI
- **Dynamic columns** — add, rename, reorder (drag), change type (text/number), delete
- **Inline editing** — click any cell to edit (human mode) or use explicit forms (agent mode)
- **Sorting & filtering** — per-column with debounced search
- **Pagination** — configurable page size (25/50/100)
- **CSV export** — one-click export with dynamic column names
- **JSON data store** — row data stored as JSON, no schema migrations needed
- **Dual-mode UI** — human-optimized + AI-agent-optimized (`?agent=true`)
- **SQLite persistence** — auto-creates schema and seeds a default table on first run

## Quickstart

```bash
git clone https://github.com/clawnify/OpenTable.git
cd open-table
pnpm install
pnpm run dev
```

Open `http://localhost:5174` in your browser. Data persists in `data.db`.

### Agent Mode (for browser automation)

Append `?agent=true` to the URL:

```
http://localhost:5174/?agent=true
```

This activates an agent-friendly UI with:
- Explicit "Edit" / "Rename" / "Delete" buttons (no hover or double-click interactions)
- Larger click targets for reliable browser automation
- Column management buttons directly in the table header
- Table management buttons in the tab bar

The human UI stays unchanged — click cells to edit, drag columns to reorder, right-click for context menus.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | Preact, TypeScript, Vite |
| **Backend** | Hono, Node.js |
| **Database** | SQLite (better-sqlite3) |
| **Icons** | Lucide |

### Prerequisites

- Node.js 20+
- pnpm (or npm/yarn)

## Architecture

```
src/
  server/
    schema.sql  — SQLite schema (_tables, _columns, _rows)
    db.ts       — SQLite wrapper + seed logic
    index.ts    — Hono REST API (tables, columns, rows, CSV export)
  client/
    app.tsx           — Root component + agent mode detection
    context.tsx       — Preact context for table state
    hooks/use-table.ts — Multi-table state management
    components/
      table-tabs.tsx    — Tab navigation for multiple tables
      table-header.tsx  — Dynamic column headers (sort, rename, drag, add)
      table-row.tsx     — Dynamic row rendering + inline edit
      add-row-form.tsx  — New row form from dynamic columns
      data-table.tsx    — Main table container
      toolbar.tsx       — Table name + action buttons
      pagination.tsx    — Page controls
```

### Data Model

Tables use a JSON data store pattern — row data is stored as `JSON` objects keyed by column ID. This means column operations (add, rename, reorder, delete) only touch metadata, never requiring `ALTER TABLE`:

```sql
_tables  (id, name, position)
_columns (id, table_id, name, type, position)
_rows    (id, table_id, data JSON, created_at, updated_at)
```

## Community & Contributions

Contributions are welcome — open an issue or submit a PR.

<!-- clawnify:access:start -->
## Sign-in and access

On [Clawnify](https://clawnify.com), sign-in, access and roles are run by the platform, not written into this app: they are the code where one mistake exposes your data.

- **One sign-in for every app.** Your team signs in to Clawnify once. This app has no login page, password reset or user table of its own.
- **Private by default.** Only your workspace's members and agents can open it. Every other request is refused before it reaches the app's code. Owners can require two-factor sign-in.
- **People and roles.** Each request carries the verified person (`user(c)` from `@clawnify/app`), and `members(env)` (0.4.20 and later) lists the workspace with names, photos and roles. `hasRole(c, "admin")` keeps an action to admins on Team plans and above.
- **Public only where declared.** As shipped, every path is private. To open one to anyone, such as a form or a webhook, list it under `api.public_routes` in `clawnify.json`.

Running this app outside Clawnify? There is no sign-in in the code, so put your own in front of it. [How access works](https://docs.clawnify.com/concepts/apps/#who-can-open-your-app)
<!-- clawnify:access:end -->

## License

MIT
