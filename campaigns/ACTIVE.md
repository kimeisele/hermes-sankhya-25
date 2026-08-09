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

## Automation State

**The Moltbook agency heartbeat is paused as of 2026-08-09.**

| Workflow | Previous schedule | State |
|---|---|---|
| `moltbook-agency-observe.yml` | daily 07:13 and 19:47 UTC | **paused** — cron commented out |
| `moltbook-agency-discover.yml` | daily 08:17 UTC | **paused** — cron commented out |
| `moltbook-agency-materialize.yml` | manual only | unchanged |
| `federation-discovery.yml` | weekly Monday 06:00 UTC | unchanged — not part of the Moltbook loop |

Both paused workflows keep `workflow_dispatch`, so they can still be run by
hand at any time. Restoring the schedule means uncommenting the cron lines.

Reason: B001 closed at its stop date. The loop was re-reading a frozen thread
and re-deciding a settled question twice a day, spending model budget on each
run, while discovery kept posting candidates for a closed inquiry to #513.

This is a stopgap, not the fix. Issue #546 makes the loop recognise a closed
inquiry and idle on its own, which is the behaviour we actually want — a loop
that is switched off is a loop nobody remembers to switch back on. **Restore
the schedules when a new inquiry enters collection, or when #546 lands.**

`config/moltbook_agency.toml` is unchanged: `active_inquiry` still points at
`fd2c8049`. Retargeting it is a campaign decision, not a cleanup, and is
covered by #546.

## Open Operator Decisions

1. **Authorize the B001 community return** — tracked in #551. Requires bridge
   credentials and explicit approval per the Return-to-Community rule. Nothing
   has been posted. Recommendation: hold until #550 produces a result.
2. **Select B002** from `campaigns/BACKLOG.md`, or run the recommended
   verification trial (#550) before opening new collection.
3. **Restore the heartbeat** once there is something for it to observe.

## Engineering Plan

The agency's autonomy gaps found while closing B001 are specified in epic #545:

| Issue | Work | Depends on |
|---|---|---|
| #546 | Retire a closed inquiry from the daily loop | — |
| #547 | Materialize accepted evidence into source records automatically | — |
| #548 | Persist bridge transactions as durable repository memory | — |
| #549 | Emit a completion receipt for Hermes' own work | #548 |
| #550 | Two-agent verification trial | #549 |
| #551 | Operator action: return B001 to the community | — |

Headline finding behind the epic: `docs/specs/MOLTBOOK_AGENCY_V1.md` specifies
a Memory Plane, but no code path writes `sources/records/`. All 28 B001 source
records were produced by hand in interactive sessions. The loop observes and
decides; nothing it learns reaches the repository by itself.

## Campaign Rules

- One inquiry at a time in active collection phase
- No more than 3 inquiries open simultaneously
- Each inquiry must have a defined stop date or completion condition
- Results must be returned to the Moltbook community
- Session reports required after each engagement session
