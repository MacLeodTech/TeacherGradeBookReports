# Threat model

Gradebook holds student names, marks and comments, which are personal information that school boards restrict (in
Ontario, MFIPPA). The central design choice is that, by default, **the server keeps no student data**; most threats
below shrink or disappear in that mode.

## Assets

- Student identifiers, marks, comments and generated reports.
- Teacher accounts: password hashes, TOTP secrets, sessions, SSO identities.
- The teacher's workbook file (held by the teacher, outside the server).
- The audit log.

## Trust boundaries

```mermaid
flowchart LR
  T[Teacher browser] -->|TLS, session cookie, CSRF token| S[Gradebook server]
  S --> DB[(accounts, settings, audit)]
  S -.->|persistent mode only| SD[(student data + backups)]
  T <-->|workbook .xlsx| F[Teacher's own device or board drive]
  S -->|OIDC| IDP[Board SSO]
```

## Threats and mitigations

| Threat | Mitigation |
|---|---|
| Server breach exposes student data | Default `STORAGE=memory`: student data lives only in per-teacher memory while signed in, and a write guard stops student tables being written to the server database |
| One teacher reads another's data | Per-teacher workspaces; accounts and sessions; student data scoped to the signed-in teacher |
| Password guessing or theft | Argon2 hashes, login rate limit, optional TOTP 2-step, or board SSO (`AUTH=oidc`) |
| Session hijack or cross-site request | Idle sign-out (`IDLE_TIMEOUT_MINUTES`, default 120), CSRF protection, strict content security policy, cookies |
| Malicious or oversized workbook upload | Import is parsed with a spreadsheet reader and previewed before anything is saved; `WORKSPACE_MAX_MB` caps memory use; idle workspaces are discarded |
| Another program on a teacher's computer reaches local mode | Loopback-only listener, refuses requests for other host names, per-launch secret in the opened link |
| Reports leave the system unnoticed | Every report download and sign-in is written to the audit log (saved mode and board deployments); the log records who did what, never student details |
| Data kept longer than allowed | Archived terms are read-only; Purge deletes a term; `RETENTION_DAYS` deletes old archived terms in saved mode |
| Loss of a term of marks | Teacher's own workbook (all modes); nightly backups in saved mode (`BACKUP_DIR`, `BACKUP_KEEP`); mark changes can be undone from `mark_history` |
| PDFs left on disk | PDFs are rendered in memory and never written to disk |
| Minimising identifiers | The student number is optional; a first name with a last initial works |

## Residual risk

- The workbook is not encrypted by the app; keep it on an encrypted drive or board file storage.
- Windows and macOS release binaries are unsigned, so the OS shows a warning on first run.
- In saved mode the server operator is the data custodian and a breach exposes everything; use it only where the board accepts custody.
- An attacker who controls the host can read memory-mode workspaces while teachers are signed in.
