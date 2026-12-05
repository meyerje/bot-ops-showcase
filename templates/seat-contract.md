# Seat contract

## When

New bot, rename, posture change, or a scheduled roster prune. Every active seat should meet this contract.

## Nine fields (required; field 8 defaults to no)

1. **Owned outcome** -- one sentence.
2. **Source systems** -- repos, mail, web, and so on.
3. **Output artifact** -- path plus format.
4. **Cadence** -- routine schedule, or "on clear only".
5. **Approval wall** -- what never ships without the owner.
6. **Kill metric** -- when the seat is paused.
7. **Quality-law bind** -- the seat must follow quality law (right-first, verify-before-claim). Name the domain checklist it runs before done (for example, the launch gate for a public ship, or a review queue for outreach).
8. **Build access (optional)** -- default **no**. Preferred share of the owner's included build or chat allotment, kept separate from day-to-day bot usage. No standing grants. No extra paid API keys or extra spend unless the owner clears a spend wall. Named artifacts; revoke the grant if none ship. Never grant to parked or idle seats.
9. **Autonomy tier + run bounds** -- tier: `report` (read-only), `propose` (drafts for the owner's review), or `apply` (makes changes, only inside the approval wall). Bounds: one task per run, max helpers, stop conditions. Check in at about 100 and about 160 tool calls: say what is done and what is left in 3 lines, then continue or stop and report.

## Score before create (0-2 each; need at least 10 out of 14)

Revenue proximity. Repeatability. Data readiness. Approval clarity. Non-overlap. Owner time saved. Rework risk (high rework risk without a checklist = low score).

## Rules

- Hand, then skill, then routine. Schedule a routine only after two clean manual runs.
- One outcome, one artifact, one approval wall.
- Parallelize only after the skill exists.
- A shared computer is not a trust boundary.
- Each product line is a team with its own seats, front door, folder root, and group chat. Shared infra or dev seats take tasks tagged with one product at a time.
- Every seat follows quality law: check the result before you report it; an empty draft or a review queue beats a broken send.
- Repeated engagement mistakes must land in quality law or a domain skill before the incident is closed.
- Included build access is not roster-wide. The chief of staff revokes it when a seat is performing usage theater (activity without artifacts).

## Dispatch brief (when handing work to a helper)

Tier. Read-only unless stated. Allowed sources. Output (path plus format). Stop condition. Nothing else is implied.

## Routine prompt template

Task (one line). Tier. Sources. Output path. Stop. Keep it short. Long rules live in skills, so the routine names the skill instead of pasting it.

## Decision

`create` | `defer` | `kill idea` -- the chief of staff proposes; the owner clears new seats.
