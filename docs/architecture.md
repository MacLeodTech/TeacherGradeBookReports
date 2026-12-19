# Architecture

Gradebook is a single Rust binary (axum) that serves a server-rendered web app plus a small JSON API. It computes
grades, imports and exports a teacher's `.xlsx` workbook, and renders report PDFs. The same binary runs three ways;
the only difference is where student data lives between sessions (see [PRIVACY.md](PRIVACY.md)).

```mermaid
flowchart LR
  B[Browser] -->|HTML + /api JSON| R[routes: axum]
  R --> E[engine: grade rules, pure functions]
  R --> D[(SQLite: db.rs)]
  R --> W[workbook.rs: .xlsx in/out]
  R --> P[report.rs: Typst to PDF, in memory]
  R --> A[auth.rs / oidc.rs / audit.rs]
  D -.-> M[(per-teacher in-memory DB, STORAGE=memory)]
```

## Modules (`src/`)

| Module | Role |
|---|---|
| `main.rs`, `config.rs` | Startup and environment configuration (`STORAGE`, `AUTH`, timeouts, retention) |
| `routes/` | Pages (server-rendered with minijinja) and the `/api` JSON API for the mark grid: login, account, admin, classes, students, terms, marks, comments, imports, reports, workbook, setup wizard |
| `engine.rs` | Grade calculation. Pure functions with no database or HTTP; the grid, the student page and the PDF all call `compute`, so the server is the single source of truth for the numbers |
| `db.rs`, `migrations/` | SQLite access and schema. The server database holds accounts, sessions, teacher settings, the comment bank and the audit log; student data lives in the same file only when `STORAGE=persistent` |
| `marks.rs` | Writing marks. Every change goes to `mark_history`, so it can be undone and reports know what changed since they were last generated |
| `workbook.rs`, `import.rs`, `export.rs`, `starter.rs` | The teacher's workbook (one `.xlsx` with classes, students, marks, comments and report history), spreadsheet import with preview, and the starter sheet |
| `report.rs`, `color.rs`, `templates.rs` | Report view-model and PDF rendering with an embedded Typst engine. PDFs are rendered in memory and never written to disk |
| `auth.rs`, `oidc.rs` | Passwords (Argon2), optional TOTP 2-step, and board single sign-on |
| `audit.rs`, `backup.rs` | Audit log (who did what, never student details) with retention; nightly database backups in saved mode |
| `local.rs` | Local mode: listens on 127.0.0.1 only, no passwords, opens the browser at a link with a per-launch secret |

## Deployment modes

| Mode | Student data at rest | Set by |
|---|---|---|
| Local | In memory; the teacher saves the workbook | `gradebook local` |
| Hosted, in memory (default) | Per-teacher in-memory database while signed in; the teacher saves the workbook | `STORAGE=memory` |
| Hosted, saved | Server database, with backups, retention and audit | `STORAGE=persistent` |

## Build and release

Docker image plus release binaries for Linux, macOS and Windows (unsigned; see PRIVACY.md). CI and release flow are in
[ci.md](ci.md).
