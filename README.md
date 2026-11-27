# Land cooperative document system: case study

A production system I built and run for a land cooperative in Suez, Egypt (~460 members, ~780 plots of farmland).
The office uses it every day to find a plot or member and print official Arabic documents. Members see their own
plots online.

> **Why a case study and not the code:** the code belongs to the cooperative, and the real system holds members'
> national IDs and scanned contracts. This repo explains what I built, how, and why, with diagrams and the
> decisions behind them.

| | |
|---|---|
| **Stack** | Python · Odoo 20 (ORM, QWeb, OWL 3) · PostgreSQL 18 · wkhtmltopdf · PowerShell · GitHub Actions |
| **Users** | Secretary, general secretary, manager, ~460 members (portal) |
| **Scale** | 27 official documents + 4 full paper sets · 13 data models · 200+ automated tests |
| **Status** | Live since 2026 · moving from a laptop to an office server with a scripted cutover |

---

## 1. The problem

Before this system, every paper (land declarations, statements for the bank, building permits, membership transfers)
was typed by hand in Word from old registers. It was slow, numbers and names were often wrong, and nobody could
say who printed what, or whether it was paid.

## 2. What it does

- **Search → print:** search by plot number, member name or national ID; one click opens the right document with
  the owner, area and boundaries already filled in. Every document is right-to-left Arabic and fits on one A4 page.
- **Approval chain for legal papers:** membership and transfer papers need the secretary, then the general secretary,
  then the manager. Then they print **once**; a reprint needs a new approval.
- **Print register with money:** every print is logged with its receipt number, who printed it, and the amount.
  Reprints count as 0, so the day's income is right.
- **Member portal:** members log in and see their plots, request documents, and ask to correct their details.
  The changes wait for staff approval.
- **Plot archive:** scanned papers and photos per plot (auto-rotated, shrunk), with role-based rights.
- **Land map:** plot shapes taken from a scanned paper map. Staff link each shape to its plot in an editor I built,
  and the map shows missing data and print activity by colour.

## 3. Architecture

```mermaid
flowchart LR
    subgraph Office["Office network"]
        S[Staff browsers] -->|HTTP 8069| O
    end
    M[Members] -->|portal /my| O
    subgraph Server["Office server (Windows)"]
        O[Odoo 20<br/>models · wizards · QWeb reports · OWL map] --> P[(PostgreSQL)]
        O --> F[(Filestore<br/>scans, photos)]
        B[Daily backup 13:00<br/>dump + files, 14 days] --> P
        B --> F
    end
    G[GitHub: private repo + CI] -->|deploy script: pull, upgrade, check log| O
    L[Developer laptop<br/>tests on a throwaway DB] --> G
```

**Main parts**

| Part | Responsibility |
|---|---|
| Models | member, plot (owners, boundaries), print log, approvals, change requests, archive, map shapes |
| Print wizard | one window for all documents: fills the fields, checks the owner, asks for the receipt, logs the print |
| QWeb templates | one template per paper; full "sets" join several pages into one PDF |
| `roles.py` | the **only** place that maps Odoo groups to the cooperative's roles |
| Portal controllers | member pages; every query is limited to the logged-in member's own records |

## 4. Design decisions and trade-offs

| Decision | Chosen | Not chosen | Why |
|---|---|---|---|
| What an approval approves | A **snapshot** (JSON) of the exact values in the print window | Re-reading live data at print time | The approver signs off on exactly what will be printed; data changed after approval can't slip in |
| Where role logic lives | One module (`roles.py`) | `has_group()` checks spread everywhere | One place to change; CI fails if `has_group(` appears anywhere else |
| Reprints | Detected by same receipt + document + plot → amount 0 | Trusting staff to mark reprints | The money total stays right without relying on memory |
| Member edits | A change request that staff approve | Members writing to their record directly | Owners and national IDs are legal data; every change has a reviewer and a trace |
| Receipt "later" | An explicit checkbox + a to-do for the person who printed | Simply making the receipt optional | A forgotten receipt and a "later" receipt must not look the same; managers see the open ones |
| Neighbours from the map | Geometry from the scan, reviewed by a person | Writing them in automatically | The scan can't tell a road from a plot line; a human checks a review sheet before import |

### Approval flow

```mermaid
stateDiagram-v2
    [*] --> Pending: secretary sends the print
    Pending --> Pending: secretary ✓ → general secretary ✓
    Pending --> Approved: manager ✓
    Pending --> Declined: any approver ✗
    Approved --> Printed: printed ONCE (rebuilt from the snapshot)
    Printed --> [*]
    Declined --> [*]
```

## 5. Security

- **Least privilege by role:** the secretary can search and print but not edit members or plots. Their edits go
  through a request the general secretary approves. Rights are in an access file and are tested.
- **Portal isolation:** a member's pages search only records linked to their own login. Tests check that a member
  never sees another member's plot (the IDOR class of bug).
- **No personal data in git:** CI fails if a spreadsheet, dump, backup or photo outside `static/` is tracked.
  The guard hook below also refuses to stage them.
- **Guard rails for the AI assistant I work with:** a hook blocks the 3 most dangerous commands: tests against the
  live database, a module upgrade while the service runs, and committing personal files. It fails safe: if it can't
  tell whether the service is running, it blocks.

## 6. Reliability and operations

| Practice | Detail |
|---|---|
| Tests | 200+ tests on a **throwaway database** (Odoo's test teardown once damaged real files when run on the live DB; that is why the rule exists) |
| CI | GitHub Actions on every push: Python compile, XML/JSON, Odoo-20-specific traps, report charset, access file, manifest, personal data. Mutation-tested: I planted mistakes to check the checks catch them. |
| Backups | Daily database dump + file zip, kept 14 days. The health check fails if the newest backup is older than 26 h or under 1 MB, and warns if it is 20% smaller than the previous one. |
| Health check | Every working day: backup age/size, service, website, disk, on both machines; one line: ALL OK / N problems |
| Deploys | One command: refuses unpushed code, then the server pulls, stops, upgrades, starts, and scans the log for errors |
| Server move | Scripted cutover: counts on both sides must match, SHA-256 checks on the transferred files, a safety dump of the old copy, a real PDF rendered as proof, and the laptop is untouched so rollback is "start the old service" |

## 7. Data work

- **Imports from paper:** boundaries and national IDs came from photos of old papers and government spreadsheets.
  Every import produced a **review sheet** first; only rows a person confirmed were written. Existing IDs and owners
  are never overwritten.
- **Boundaries from a scanned map:** plot outlines were detected in the scan, corrected by hand, and then neighbours
  were found by geometry (within 12 px along at least 40 px). I validated the result against 124 hand-typed sides:
  106 matched, and the misses were typos or plots missing from the map. This filled ~2,000 empty sides, all flagged
  for review.

## 8. What I learned

- Put the rules where they can't be skipped: database constraints, one roles module, hooks and CI rather than notes
  in a README.
- Test the tests: two of my own CI checks had bugs that only planted mistakes revealed.
- A rehearsal is not a runbook. The move only became safe when every step was a script that ends in RESULT OK.
- Static analysis misses framework "string wiring" (Odoo finds models by name), so tests are the real safety net.

## 9. Next

Members' app (installable PWA, built and tested), a cloud server with HTTPS so members can use it from anywhere,
then online payment through a hosted payment page.

---

*How I work: I build with an AI coding assistant. I designed the system, made the decisions above, reviewed and
tested the code, and run it in production.*
