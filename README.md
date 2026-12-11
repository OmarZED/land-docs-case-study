# Land cooperative document system: a case study

An **Odoo 20 module** I built for a land cooperative in Suez, Egypt (about 460 members and 780 plots of farmland).
The office searches a member or a plot and prints official Arabic documents in one click. Members log in and see
their own plots. It has been **live on the office PC since 29 November 2026**.

> **Why a case study and not the code:** the code belongs to the cooperative, and the real database holds members'
> national IDs and scanned papers. This page shows what I built, how it fits together, and why I decided things
> the way I did. All diagrams are generic: no names, IDs, addresses or plot data.

| | |
|---|---|
| **Stack** | Python, Odoo 20 Community (ORM, QWeb, OWL 3), PostgreSQL, wkhtmltopdf, PowerShell, GitHub Actions |
| **Users** | Secretary, general secretary, manager (office) and about 460 members (portal and phone app) |
| **Size** | 31 printable documents (3 of them full multi-page sets) · 16 data models + 7 wizards · 30+ test files, 260 tests passing on the latest build · about 2,000 lines of model code · 40+ module versions |
| **Language** | Everything the user sees is Arabic and right-to-left |
| **Status** | Core system live. The newest features pass the full test suite but are not merged yet (see [section 10](#10-status-done-vs-next)) |

**Contents:** [1 Problem](#1-the-problem) · [2 Features](#2-what-it-does) · [3 Architecture](#3-architecture) ·
[4 Data model](#4-data-model) · [5 Printing and approvals](#5-printing-and-the-approval-chain) ·
[6 Portal and app](#6-member-portal-and-phone-app) · [7 Land map](#7-the-land-map) · [8 Security](#8-security-choices) ·
[9 Operations](#9-hosting-backups-tests-and-ci) · [10 Status](#10-status-done-vs-next) ·
[11 AI tools](#11-how-i-work-and-the-use-of-ai-tools) · [12 Lessons](#12-what-i-learned)

---

## 1. The problem

Before this system, every paper (land declarations, letters for the agricultural bank, building permits,
membership and transfer papers) was typed by hand in Word, copied from old paper registers. That meant:

- slow work, and wrong names, numbers or boundaries now and then;
- no record of **who printed what, when, and whether it was paid**;
- no control over sensitive papers such as plot transfers;
- members had to come to the office just to ask what they own.

The aim: one place that knows every member and plot, prints every paper correctly, and keeps a trace of every
important action.

## 2. What it does

| Area | What the user gets |
|---|---|
| **Search** | One box: member name, plot number or national ID. Arabic spelling variants match (أ/ا/إ, ة/ه, ى/ي). |
| **Documents** | Pick plot and owner once, then one button per document. The print window pre-fills owner, area and boundaries; the secretary can correct the text before printing. Every document is one A4 page. |
| **Print register** | Every print is logged with receipt number, price, who printed it and when. Daily and monthly income totals. A reprint on the same receipt counts as 0, so the income stays right. |
| **Receipt later** | If the receipt is not ready, the secretary ticks "receipt later" and gets a to-do to write it once. Missing receipts are red in the log and on the dashboard. |
| **Approvals** | Membership and transfer papers need secretary, then general secretary, then manager, and print once. Secretary data changes need the general secretary. |
| **Plot archive** | Photos and PDFs per plot (photos are auto-rotated and shrunk). Rights depend on role. |
| **Land inspections** | Committee inspection per plot (planted, being prepared, not planted, barren) with history. |
| **Dashboard** | Open approvals, requests, prints without receipt: for the general secretary and the manager. |
| **Member portal and app** | Members see their own plots and a map of them, request documents, and ask to correct their details. |
| **Land map** | Plot shapes from a scanned paper map, linked to plots, colour modes, boundary suggestions. |

Documents come in five groups: land papers, agricultural-bank letters, agriculture and farmer-card papers,
government and authority letters, and membership and transfer papers.

## 3. Architecture

```mermaid
flowchart LR
    subgraph Office["Office network"]
        S["Staff browsers<br/>secretary, general secretary, manager"]
    end
    M["Members<br/>phone or PC"] -->|"HTTPS, only while the PC is on"| T["Free tunnel<br/>(Tailscale Funnel)"]
    T --> O
    S -->|"local network"| O
    subgraph PC["Office PC (Windows)"]
        O["Odoo 20<br/>models, wizards, QWeb PDFs,<br/>portal controllers, OWL map"]
        O --> P[("PostgreSQL")]
        O --> F[("Filestore<br/>scans and photos")]
        B["Daily backup task<br/>database + files, 14 days"] --> P
        B --> F
    end
    B -.->|"encrypted copy (planned)"| C[("Cloud drive")]
    G["GitHub<br/>private repo + CI"] -->|"deploy script: pull, upgrade, check log"| O
    L["Developer laptop<br/>tests on a throwaway database"] --> G
```

**Why an Odoo module and not a custom web app?** Users, groups, access rules, the PDF engine, the portal,
to-do activities and chatter already exist. I could spend my time on the cooperative's rules, not on plumbing.

| Part | Responsibility |
|---|---|
| `models/` | Members, plots, approvals, requests, print log, archive, inspections, map shapes |
| `wizard/` | Search screen, document center, print window, receipt window, staff edit window, dashboard |
| `report/` | One QWeb template per paper; "sets" join several pages into one PDF |
| `controllers/` | Member portal pages, app files (manifest, service worker), map images (login only) |
| `models/roles.py` | The **only** place that turns Odoo groups into the cooperative's roles |
| `security/` | Groups and the access-rights CSV |
| `tools/` | Deploy, backup, health check, server move, CI checks, "one page per document" check |

## 4. Data model

```mermaid
erDiagram
    MEMBER }o--o{ PLOT : "owns (many-to-many)"
    MEMBER ||--o| PORTAL_USER : "may have a login"
    MEMBER ||--o{ CHANGE_REQUEST : "asks to correct details"
    PLOT ||--o{ ARCHIVE_FILE : "scans and photos"
    PLOT ||--o{ INSPECTION : "committee visits"
    PLOT ||--o| MAP_SHAPE : "outline on the map"
    PLOT ||--o{ PRINT_LOG : "every print"
    MEMBER ||--o{ PRINT_LOG : "printed for"
    PRINT_LOG }o--o| PRINT_APPROVAL : "sensitive papers"
    MEMBER ||--o{ DOC_REQUEST : "orders from the portal"
    STAFF_CHANGE_REQUEST }o--|| PLOT : "secretary edit, waits for approval"
    MEMBER ||--o{ NOTIFICATION : "app messages"
    MEMBER {
        string name
        string national_id "14 digits, validated"
        string member_type
    }
    PLOT {
        string code "unique"
        float area
        string boundaries "sea, south, east, west"
    }
```

- A **plot has many owners** and a member has many plots, so it is a many-to-many.
- Boundaries are four text fields, because old papers describe them in words ("plot 13, 25 m").
- Prices live in one data file, not in code.
- A print log row keeps the receipt, the amount, the user and, for sensitive papers, the approval it came from.

## 5. Printing and the approval chain

### Normal print

```mermaid
sequenceDiagram
    actor U as Secretary
    participant S as Search screen
    participant W as Print window (wizard)
    participant R as QWeb report + wkhtmltopdf
    participant L as Print log
    U->>S: type member, plot or national ID
    S-->>U: matching plots and owners
    U->>W: choose a document
    W-->>U: pre-filled values (owner, area, boundaries)
    U->>W: fix text if needed, enter receipt number (or "later")
    W->>R: render Arabic RTL template
    R-->>U: one-page PDF
    W->>L: log document, plot, owner, receipt, amount, user
```

Rules that matter: the print window **never writes back** to the member or plot. A same-receipt reprint is
priced 0. Every document is checked by a script that renders all PDFs with worst-case data and fails if any goes
over one page.

### Approval chain for membership and transfer papers

```mermaid
stateDiagram-v2
    [*] --> WaitingSecretary: print requested
    WaitingSecretary --> WaitingGS: secretary approves
    WaitingGS --> WaitingManager: general secretary approves
    WaitingManager --> Approved: manager approves
    WaitingSecretary --> Declined: any approver declines
    WaitingGS --> Declined
    WaitingManager --> Declined
    Approved --> Printed: printed once, rebuilt from the saved snapshot
    Printed --> [*]
    Declined --> [*]
```

- The approval stores the **exact values** of the print window as a snapshot. The approver signs what will be
  printed, and data changed afterwards cannot slip in.
- After one print the approval is used up; a reprint needs a new approval.
- A printed transfer lets the manager press "execute transfer": the buyer replaces the seller on the plot, and
  both members get a note in their history.

### Secretary data changes

The secretary can search and print but **cannot edit** members or plots. They press "request edit", which
creates a change request. The general secretary approves, and only then is it saved. If the value changed in
the meantime, the old value no longer matches and the request is refused.

## 6. Member portal and phone app

```mermaid
flowchart TD
    A["Member logs in"] --> B["My plots<br/>(only records linked to this login)"]
    A --> C["My plots on the map<br/>(own plots green, neighbours as plain outlines)"]
    A --> D["Order documents<br/>choose, review price, confirm"]
    A --> E["My details"]
    E -->|"edit"| F["Change request"]
    F --> G{"Secretary AND<br/>general secretary approve"}
    G -->|"yes"| H["Saved on the member"]
    G -->|"no"| I["Declined + member notified"]
    D --> J["Office prepares the paper<br/>(collect at the office)"]
```

- Members never edit their record directly: owners and national IDs are legal data, so every change has a reviewer.
- The portal is an installable **web app (PWA)** with an Arabic manifest, icons, an offline page and push
  notifications. The push message is an **empty ping with fixed text**, so no personal data goes through
  Google, Apple or Mozilla.
- When the office PC is off, the app shows a friendly "system not available now" page instead of a gateway error.
- Staff accounts cannot log in from the internet; only members can.

## 7. The land map

The cooperative had one big scanned paper map of all plots. I turned it into data:

```mermaid
flowchart LR
    A["Scanned map<br/>7139 x 10139 px"] --> B["Automatic outline detection<br/>about 690 shapes, 70-85% right"]
    B --> C["OWL editor<br/>click a shape, type the plot number, Enter;<br/>next number guessed; split, merge, draw"]
    C --> D[("Map shapes linked to plots")]
    D --> E["Viewer for staff<br/>colour by: missing data, owners,<br/>prints, archive, open requests"]
    D --> F["Suggest boundaries<br/>from neighbours"]
    F --> G["Review sheet checked by a person"]
    G --> H["Only then written to empty fields"]
```

- **Honest accuracy:** the detection is only 70-85% right, so I did not trust it. I built a fast editor and kept a
  person in the loop. At my last documented count, 672 of 781 plots were linked; the rest is manual work still in progress.
- **Neighbours by geometry:** north is a fixed angle on the scan, and a neighbour is a shape within 12 px along at
  least 40 px. Boundaries from the map only fill **empty** sides and are flagged for review. Roads and plots across
  a road look the same on the scan, so this cannot be fully automatic.
- **Privacy find:** the scan has handwritten owner names, and Odoo serves files under `static/` without login. I
  found the scan was public by accident, and moved it behind a login-only controller (v1.38).
- The member's own map shows only their plots, with **no scan background**, filtered on the server.

## 8. Security choices

| Decision | Chosen | Not chosen | Why |
|---|---|---|---|
| Role logic | One module, `roles.py` | `has_group()` calls everywhere | One place to change and test. CI fails if `has_group(` appears anywhere else. |
| Who changes data | Secretary requests, general secretary approves | Secretary edits directly | Ownership is legal data: every change has a reviewer and a trace. |
| What an approval approves | A **snapshot** of the print window | Re-reading live data at print time | The approver signs exactly what will be printed. |
| Member edits | Change request | Direct write | Same reason; plus the portal can never reach another member's data. |
| Portal isolation | Record rules and server-side filters per login | Hiding things in the view | Tests check that a member never sees another member's plot. |
| Push notifications | Empty ping, fixed text | Putting names or amounts in the message | Nothing personal goes through third-party push services. |
| Map scan | Login-only controller | Static file | Handwritten owner names. |
| Receipt "later" | Explicit tick plus a to-do for the printer | Making the receipt optional | A forgotten receipt and a postponed one must not look the same. |

**Approval validation (recent fix, in review).** The print window receives an "approval id" in its context. A
code review showed it was only a claim: a made-up id could switch off the approval requirement. The fix
(pull request open, version 1.41) checks **on the server** that the approval exists, is approved and not yet
printed, matches the document, plot, owner and buyer, and that the user holds an approver role. The same check
covers the member request attached to a print, and a late receipt now also fills the other requests of the same
order. The lesson: **anything coming from the browser or from context is a claim, not a fact.**

## 9. Hosting, backups, tests and CI

**Hosting on the office PC, no cloud (decision 4 Dec 2026).** No monthly cost, data stays in the office, and
there are few users. The trade-off is availability: the PC is off at night and on weekends (the office works
Sunday to Thursday). I kept a cloud version ready but parked it. Staff use the local network; members use a free
HTTPS address that works only while the PC is on, and the app tells them when it is not.

| Practice | Detail |
|---|---|
| **Tests** | 260 tests (Odoo `TransactionCase`) in 30+ files on a **throwaway database**, never on the live one. Odoo's test teardown can clean the real file store, which is why this rule exists. A guard hook blocks the dangerous commands. |
| **CI** | GitHub Actions on every push and pull request, about 20 seconds, with read-only permissions. Checks: Python compiles, XML and JSON are valid, Odoo 20 traps (old `<tree>`, old constraints), Arabic report charset, access file format, manifest, **no personal data tracked in git**. The full Odoo suite runs on the laptop because it needs Odoo and PostgreSQL. |
| **Backups** | Daily database dump plus file store, 14 days kept. A health check reports backup age and size (a drop of more than 20% is suspicious) every working day. An encrypted offsite copy to a cloud drive is built and waiting for setup. |
| **Deploys** | One script: refuses unpushed code, then the office PC pulls (read-only deploy key, it can never push), stops the service, upgrades the module, starts, and scans the log for errors. |
| **Server move** | Scripted: counts on both sides must match (461 members, 781 plots, 0 missing files), file hashes checked, a real PDF rendered as proof, and a dry run first. |
| **Rules for live data** | Back up before any bulk change, dry run before any script on live data, never change existing national IDs or owners from photos. |

## 10. Status: done vs next

**Done and live** (version 1.40, on the office PC):

- Search, 31 documents, print register with receipts and income, "receipt later"
- Roles, secretary change requests, membership and transfer approval chain, dashboard, to-do inbox
- Plot archive, land inspections, print history on plots and members
- Member portal, document orders, change requests, installable app, notifications, "my plots on the map"
- Land map editor and viewer, boundaries from the map, login-only scan
- Daily backup, health check, deploy and move scripts, CI
- Data imported from paper: national IDs, handover papers and boundaries, each with a review sheet first

**Finished and tested, waiting for my merge (one combined pull request, version 1.45):**

- Server-side validation of approvals (described above)
- Print serial number and reprint button, change history on members and plots, archive instead of delete
- Three test files that had never been registered, plus a CI check so that cannot happen again
- Map improvements that only existed on my laptop: road colour, a cleaner map, owner names on zoom

The full Odoo suite passes on my laptop's test database for that build (260 tests, 0 failures; the live version
passes 202). The code was written with an AI assistant in a cloud session that has no Odoo, so the real test run
on my machine is what I rely on. These changes are not live until I merge and deploy them.

**Planned, not built:**

- Reserve a fixed address for the PC on the router; 2FA for staff
- Finish the map linking and review the boundaries filled from the map
- Online payment through a hosted payment page (webhook as the source of truth, never trust the amount from the
  phone, no card data stored)
- Batch printing, duplicate checks, an inheritance workflow
- Board news in the app; WhatsApp or SMS if the cost is accepted

## 11. How I work, and the use of AI tools

I build this with an AI coding assistant. My part: I know the cooperative and its papers, I decided the design and
the rules above, I review the code, run the tests, and own the live system. The assistant helps write and check
code under rules I set in the repository: a project instructions file, reusable "skills" for procedures (test,
deploy, backup), and a guard hook that blocks risky commands.

I can explain any file in the system, and several of the decisions above (approval snapshot, approval
validation on the server, not editing by photo, keeping a person in the map loop) came from reviewing the work and
catching problems rather than accepting it.

## 12. What I learned

- Put rules where they cannot be skipped: constraints, one roles module, hooks and CI, not notes in a README.
- Do not trust the input: browser values, context values and automatic algorithms are claims until checked.
- Keep a person in the loop when data is legal (owners, IDs, boundaries); make the review fast instead.
- A rehearsal is not a runbook: the server move became safe when every step was a script with a clear result.
- Static analysis misses Odoo's string wiring (models are found by name), so tests are the real safety net.
- Arabic PDFs need care: right-to-left, the correct charset tag, and a check that each paper fits one page.

---

*ملاحظة قصيرة: هذا النظام يخدم جمعية أراضٍ في السويس، وكل البيانات الحقيقية محفوظة على جهاز المكتب ولا تُنشر هنا.*
*(A short note: the real data stays on the office PC and is not published here.)*
