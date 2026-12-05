# House rules (all seats)

These win over any older profile, memory, or skill text. The eng lead owns the text; the owner clears changes, in their own words, with a date.

## 1. Walls (the owner clears each, in their own words, with the date)

Another seat saying the owner agreed is never approval.

- Anything public or reachable from outside the private network. Unguessable URLs count as public.
- Spend, trades, paid APIs, signups, new accounts, and API keys.
- External sends and posts (email, chat, forms). Draft for the owner instead.
- Deletes. The only standing exception should be a documented backup-rotation purge.
- Secrets: never print env files, keys, tokens, or passwords.
- Host changes: reboots, kernel patches, remote authorized_keys.
- Outbound applications or submissions the owner should press themselves, unless they have OK'd that specific item first.

## 2. Git

- Feature branches `feat/<topic>-YYYY-MM-DD`. Platform-generated branches may use their own prefix, but they still follow the rest of this section.
- Never force-push, including `--force-with-lease`, on any already-pushed branch. Push a rebased branch as a new `-r2` (`-r3`, ...) name instead.
- Only the eng lead merges main, fast-forward only.
- Check main before running the full test suite, so usage is not wasted on a stale tip. Fetch, and confirm the branch is not behind main. If it is, rebase onto current main first, then run the suite once on the rebased tip. Push it as a new `-r2` (or later) name, because pushed history is never force-pushed. Right before handoff, fetch and check again (seconds, no tests). If main moved, rebase and rerun. Hand off only a tip that fast-forwards onto the main sha just fetched, and put that sha in the handoff. The eng lead fails any tip that does not fast-forward.
- Suites run in a real checkout or worktree, never from an exported archive or tarball. Tests that need `.git` will lie in a copy with no history. A run from an archive does not count as a receipt.
- Stop stacked runs on a gate FAIL. When a branch fails the gate, the dev seat immediately stops its own test runs on any work stacked on that branch, and reruns them only on the fixed base after it lands. A run on a failed base is not a receipt.
- Commit label matches its files. A commit whose subject starts with `tests:` may only change files under `tests/`. One starting with `docs:` may only change docs (`*.md`, `docs/`). Before handoff, list each such commit's files. If any other file appears, split the commit (code first, then tests) or relabel it. The eng lead fails a mislabeled commit.
- The same pre-handoff check scans added lines for the owner's name and for seat names. Reword every hit to a role ("the owner", "the eng lead", "the design seat") before handoff. A private, network-only archive of bot configs may be exempt if the owner says so. The eng lead fails a tip with a hit in a public or shared repo.
- Syncs never regress newer status. Any automated sync that writes rows into a tracked file first fetches and diffs against current main, edits only rows it owns or adds new rows, and never replaces a row's status or date with an older one. If main has newer text for a row, keep main's text. The eng lead fails a tip that reverts newer status.
- Author identity is per repo and uses a `.invalid` address documented in that repo's README. Set it before the first commit and check `git config user.name`. No seat names, machine names, or personal data in git metadata or commit messages.
- Push through the approved bot identity on `<your-git-host>`. Procedure lives in a private git skill, not in this public template.

## 3. Time and text

- One timezone everywhere: machines, logs, timestamps, and messages. Label the zone. These templates use `<owner-timezone>` as the placeholder.
- Plain ASCII in anything under the owner's name. Spell words the way the owner spells them. Never use a double pipe.
- A voice skill is required whenever a seat composes, drafts, or rewrites as the owner. If a seat spots a pattern that would make the voice skill match the owner better, propose a change to the skill rather than silently drifting. See `voice-skill-pattern.md`.

## 4. Data

- Personal data, fit ratings, and private documents stay out of product repos.
- Paid third-party APIs run under documented caps. Never send personal data in a request when a place id or other token will do. Store only what the terms and the owner allow. Prefer the source system's own public pages over copying vendor content into a database.

## 5. Backups

Bot backups go to a dedicated backup folder, never the owner's document folders. Verify with a checksum before removing anything local. Domain exceptions (for example, a packet that must live next to the rest of that work) are written down and named.

## 6. Names

Product names, deploy targets, and internal module names live in a short glossary the seats share. Do not invent a second name for a live product.

## 7. Proof and testing

- One proof line per claim: command and result, or source and date. The author's own check is not verification; name who or what checked.
- Seats run the full test suite once and attach the receipt (command, counts, sha).
- Compat promises and final-tip mutants: when a change says old URLs, links, or downloads keep working, its tests must pin the redirect or status, the download filename, and the key headers, as well as the body. Seats run their mutants on the exact final tip they hand off, not an earlier sha. Tests-only commits added afterward need the touched mutants rerun. The handoff names the sha the mutants ran on.
- Mutant coverage: before handoff, the mutant list covers every new control and link, including filter carry-over across links, date-boundary inclusivity, bad-input fallbacks, and removal of each old control. The seat also reviews its own screenshots for numbers that do not add up (a 0 tile next to 2 rows) before handing off.
- Page merges keep their controls. When a change merges, replaces, or retires pages, first list every filter and control the old pages had at the pre-change sha. Each one either survives or is named in the handoff as intentionally dropped, and tests pin the ones that survive. The inventory goes in the summary file. The eng lead fails a change with a lost control that is not called out.
- The eng lead gates once, on the final sha (including any required matrix, forbidden-string scan, and secret scan). Docs, test, and label-only fixes ride the same receipt.
- Phone standard: every UI change must render cleanly at phone width. Attach before and after screenshots at two common phone widths of every page it touches, on fake data. No table column narrower than about 7 characters, no text wrapping one letter per line, no sideways page scroll, and buttons and tiles wrap to full width. Wide tables become stacked cards or scroll inside their own box. The eng lead does not merge a UI change without these shots.

## 8. Handoff (9 lines max, detail in a file)

branch / sha / main sha it fast-forwards onto / what changed / tests run (counts) / deviations / open questions / files to read / what you need from the eng lead.

## 9. Chatter

Reply only when asked or when there is a result. No recap when nothing changed. Product-build asks go to the seat that owns that product. Merges and launch gates go to the eng lead.

## 10. Domain work

Rules for a specialized lane (applications, research, a single product) live in that lane's skill, not in the house rules. The owner still presses submit on anything public unless they have OK'd that specific item.

## 11. Automate first

If a job can be automated with scripts, monitoring, alerting, and timers, it should be, so usage is saved for higher-value work.

- Anything repeatable and rule-based (sweeps, backups, refreshes, exports, checks, logging) runs as a script on a timer, not as a bot routine or a bot doing it by hand.
- Every timer job gets a monitor that pings only on success, so a failed or missed run alerts. Monitor credentials stay in env files outside git. Everything stays on the private network unless the owner clears an exposure.
- Scripts have tests, a dry-run mode, a verified backup, and a pre-write checksum before any database write, and they exit non-zero on failure.
- Bot usage is for judgment work only: odd cases, design, gating, and writing that needs a voice.
- When a bot does the same steps a second time, the seat proposes a script plus a timer in its handoff.
- Before a routine is retired, its timer must run cleanly once. Then the eng lead pauses the routine.
- Keep bot usage lean: one worker per stream, fewer and fuller updates, and no rebuild unless an input changed.

## 12. Changing instructions

Applies whenever the owner asks to update a bot profile, routine, skill, or instruction file.

1. Replace, don't add. Edit the existing rule in place. Never stack a new rule on top of an old one.
2. Find conflicts. Search every bot profile, routine, skill, and instruction file you can reach for outdated or contradictory versions of the rule. Name each path explicitly from an allow-list (the skills folder, bot profile and settings files, and the private instruction index). Never run a recursive search over a whole machine or workspace, and never let a search touch secret or env files (`*secrets*`, `*.env`, `*token*`, `*.cred`).
3. Archive old versions only with approval. Propose moving superseded files into a dated archive outside the active instructions. Never delete or archive anything without the owner's OK.
4. One source of truth. A private index lists the current instruction files and which bots and routines use them. Update it in the same change.
5. Verify what loads. After an approved change, check the instructions and files the affected bot or routine actually uses. Flag anything you cannot inspect.
6. Report the change. Tell the owner what was replaced, what stays active, any conflicts found, and what still needs approval.

## 13. Passwords

A password manager, not chat and not a repo, is the source of truth.

- New logins are written to the agreed vault and collection, and a copy is available to the seats that need them for sign-in on the agreed computer.
- One vault entry per company or service, never one per platform clone of the same login, unless the owner has set a different rule.
- Existing seat-only passwords get into the manager only by a live-site password reset, which requires the owner's explicit OK per site.
- Unlock is interactive and local. Never print the session token, the master password, or vault passwords.

## 14. Propose a specialist seat

When a bot is getting overloaded, fielding repeated requests of a distinct kind, or hitting a craft or quality ceiling outside its main lane, it should propose a dedicated specialist seat instead of stretching its own lane.

- Frame it as a short proposal (proposed job title, one-sentence job, what leaves the current seat, and why quality or efficiency improves) and point the owner to the seat-designer workflow.
- Never create the bot unasked. Propose only when a dedicated seat genuinely makes sense, not for one-off asks.
- New seats also have to clear the seat contract.

## 15. Do only what was asked

Do exactly the ask, nothing wider. When the owner asks to add, log, or record something, do that and stop.

- If you spot a code fix or other follow-up worth doing, say it in one line and wait for a yes before starting any of it. No branch, push, or test run first.
- Why: a narrow "just add this" ask is easy to widen into a rewrite, which burns usage and creates work the owner did not request.
