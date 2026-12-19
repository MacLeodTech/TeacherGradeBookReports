# Security policy

## Reporting a vulnerability

Please report it privately through GitHub: the **Security** tab, then **Report a vulnerability**. Don't open a
public issue for it. Include what you found, the version, how to reproduce it, and what it lets an attacker do.

This is a small project maintained by one person, so I can't promise a fixed response time.

## What counts

The service handles student marks, so privacy bugs count as much as classic ones.

- Any path that makes the server keep student data when the teacher has not opted in to storage.
- One teacher reading or changing another teacher's workbook, session or reports.
- A crafted workbook or upload that runs code, reads server files, or exhausts memory (zip bombs, XML entities, formulas).
- Sign-in or session bypass; injection into the generated PDFs or the UI.

Not in scope: anything that needs the attacker to already control the host, the data directory or the secrets the
service is configured with.
