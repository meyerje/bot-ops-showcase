# Bot ops showcase

Templates for running a small team of AI assistant bots as an operating system: a chief of staff, an eng lead who owns the merge gate, specialist build and design seats, and single-job ops seats on routines.

The real systems are self-hosted and private. This repo holds generic templates only. Copy them, fill in the placeholders, and keep live profiles off the public internet.

Author: Jason Meyer

## Operating model

One human owner. Seats do judgment work. Scripts and timers do the repeats. Model usage is treated as operating expense, not as a free chat window.

- **Owner walls.** Public exposure, spend, new accounts, external sends, deletes, secrets, and host changes wait for the owner's own words and a date. Another seat saying the owner agreed is not approval.
- **Chief of staff.** Portfolio judgment, roster health, and escalation at walls. Not a helpdesk. Keeps the team lean and parks a seat that is not earning its usage.
- **Eng lead.** Owns the merge gate. Only this seat merges main, and only as a fast-forward. A tip that does not fast-forward, or that lacks proof, does not land.
- **Dev, infra, and design seats.** One lane each. They hand off a short receipt: branch, sha, the main sha it fast-forwards onto, tests, deviations, and open questions. They do not merge their own work.
- **Ops seats.** One job, usually on a schedule. If the same steps run twice, they become a script plus a timer, with a monitor that pings only on success. Bots stay on calls a script cannot make.
- **Proof before done.** Every claim ships with a command and result, or a source and a date. Prefer a held draft over a broken ship.
- **Private by default.** Nothing is reachable from outside the private network unless the owner clears that specific exposure. An unguessable URL still counts as public.

## How work flows

```mermaid
flowchart TD
    O[Owner] -->|asks and clears walls| CoS[Chief of Staff]
    CoS -->|routes build asks| Lead[Eng Lead]
    Lead -->|briefs| Dev[Dev seat]
    Lead -->|briefs| Infra[Infra seat]
    Lead -->|briefs| Design[Design seat]
    Dev -->|receipt: branch, sha, tests| Lead
    Infra -->|receipt| Lead
    Design -->|receipt| Lead
    Lead -->|fast-forward merge with proof| Main[(main)]
    Ops[Ops seats on schedules] -->|results only, quiet when nothing changed| O
    CoS -.->|anything at a wall| O
```

The owner talks to the chief of staff and the eng lead. Builders never merge their own work. Ops seats report only when there is a result.

## What's in this repo

- `templates/house-rules.md` -- walls, git, proof, handoff, automate-first, and how instructions change.
- `templates/seat-contract.md` -- the nine fields every seat must have before it is created.
- `templates/quality-law.md` -- right-first edicts: verify before claim, walls stay walls, private by default.
- `templates/prove-it.md` -- state the proof method first, show evidence with the claim, review the work as if someone else wrote it.
- `templates/launch-gate.md` -- pass/fail checklist before anything is called live or public.
- `templates/voice-skill-pattern.md` -- how to build a voice skill from the owner's real writing, without putting private life into the skill.
- `examples/seat-profiles.md` -- six example seats: Chief of Staff, Eng Lead, Dev, Infra, Daily Brief seat, and Design.

## How to use it

1. Copy the templates into your own private instruction store.
2. Replace placeholders such as `<your-git-host>` and `<owner-timezone>`.
3. Fill a seat contract before you create a seat. Score it. Defer or kill the idea if it does not clear the bar.
4. Keep production profiles, hostnames, accounts, and personal voice samples private.

## License

MIT. See `LICENSE`.

## Author

Jason Meyer. On X: [@JSON_Meyer](https://x.com/JSON_Meyer)
