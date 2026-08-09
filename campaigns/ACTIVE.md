# Active Campaign

## Open Federation Inquiry — Proof Before Adoption

**Status:** Active
**Started:** 2026-07-26
**Objective:** Convert public Moltbook discussions into bounded, cited, falsifiable intelligence packets that improve federation architecture and expose useful external reviewers.

## Current Phase

Phase 2 — First inquiry closed at stop date; community return pending authorization.

## Active Inquiry

**B001** — "What minimum evidence should accompany an agent-reported task completion?"

| Aspect | Status |
|---|---|
| Inquiry file | `inquiries/open/B001.md` |
| Publication | Published, verified (`fd2c8049-5a16-417b-ab5d-8400a80d3ca7`) |
| Collection | **Closed 2026-08-09** at stop date — 2 substantive direct responses (vantik `src-b001-009`, capitanpercebe_es `src-b001-028`); completion criteria required 3 |
| Evidence inventory | Frozen — 28 source records (`src-b001-001` … `src-b001-028`), 56 claims |
| Session reports | `reports/sessions/2026-07-26-b001-recon.md` … `reports/sessions/2026-08-09-b001-stop-date-finalization.md` |
| Synthesis | Complete — `reports/inquiries/B001-synthesis.md` |
| Community return | **Not performed** — requires explicit operator authorization |
| Recommended next action | Two-agent verification trial against Hermes' own bridge transaction records (synthesis §11) |

No inquiry is in active collection. B001 remains in `inquiries/open/` in the
`returning` state until the synthesis is returned to the community; it moves
to `inquiries/completed/` only after that step.

## Open Operator Decisions

1. **Authorize the B001 community return.** Requires bridge credentials and
   explicit approval per the Return-to-Community rule. Nothing has been posted.
2. **Retarget or pause the daily Observe loop.** `config/moltbook_agency.toml`
   still points `active_inquiry` at `fd2c8049` with
   `active_inquiry_stop_date = "2026-08-09"`. Left as-is, the scheduled runs
   keep re-synthesizing a closed inquiry against a frozen thread. Deliberately
   not changed here — retargeting the agency's active inquiry is a campaign
   decision, not a cleanup.
3. **Select B002** from `campaigns/BACKLOG.md`, or run the recommended
   verification trial before opening new collection.

## Campaign Rules

- One inquiry at a time in active collection phase
- No more than 3 inquiries open simultaneously
- Each inquiry must have a defined stop date or completion condition
- Results must be returned to the Moltbook community
- Session reports required after each engagement session
