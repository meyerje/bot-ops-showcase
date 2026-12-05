# Launch gate

Pass/fail checklist run before a change is called live or made public.

This checklist does not replace quality law, house rules, or the seat contract. Those still win on walls, secrets, private-by-default, proof format, the phone-width UI check, and new seats or routines. Public exposure, spend, and external sends still need the owner's own words and a date.

## When to use

- Before a product, site, or service goes live or public (including unguessable URLs, share links, open ports, and public repos).
- Before telling the owner it is live or shipped.
- Not for seat or routine creation (use the seat contract). Not for a one-line typo with no user-facing or data change.

## How to run

1. Copy the table. Mark every row PASS, FAIL, or N/A.
2. N/A is allowed only on rows marked "N/A allowed", and only with a one-line reason. A silent skip is a FAIL.
3. Proof follows prove-it and the house-rules proof section: command and result, or source and date, on the same row. Never print secrets, env files, keys, tokens, or passwords; print flag names and on/off only.
4. One FAIL holds the ship as Draft. Do not override a FAIL without the owner's recorded OK.
5. A passing table is not a public-exposure clear. The owner still has to OK that specific exposure.
6. This checklist is the gate. A pasted audit prompt is not a substitute, and no audit may change code until the owner approves a fix.

## Checklist

| # | Item | Required? | How to prove |
| --- | --- | --- | --- |
| 1 | No exposed keys | Required | Scan the ship artifact (built frontend, public HTML, public repo, published image config). No API keys, tokens, or private URLs present. Report only flag names and on/off. |
| 2 | Zero secrets in git | Required | Secret and forbidden-string scan on the ship sha shows a clean tree: no tracked `.env`, `*.key`, `*.pem`, or credential files. Use the existing release gate; do not invent a second scan policy. |
| 3 | Auth works | Required if the product has login or access control; N/A allowed if it has none | Live request proof: a valid login works, an unauthenticated request is rejected, and a bad or expired session fails. Not intent. |
| 4 | Database permissions | Required if the product has a database; N/A allowed if it has none | App role cannot create, drop, or read beyond what the app needs. Credential or token files and their dirs are owner-only (mode 600 / 700). No world-readable database file. |
| 5 | API abuse and rate limits | Required if any HTTP or API surface is reachable (private network or public); N/A allowed if there is none | Burst or unauthenticated requests are limited or rejected. Limit names and numbers are read back from config, not recalled. |
| 6 | Model spend caps | Required if the product calls a paid model or paid API; N/A allowed if it does not | A hard cap (daily or monthly) exists and a test or read-back shows calls stop or alert at the cap. This check does not create a paid account or a new key. |
| 7 | Input validation | Required | Named invalid, oversized, or unexpected input is rejected server-side. Cite one pass case and one fail case (test name or command). |
| 8 | Safe errors | Required | A forced 404, 500, or validation error returns no stack trace, secret, or internal path in the client-visible body. |
| 9 | Backups restore-tested | Required if the ship has persistent data; N/A allowed if it has none | A dated backup was restored onto a non-prod target and a read-back matched. A backup existing is not proof; a restore is. Follow house rules on backup location. |
| 10 | Payments | N/A allowed unless the product takes payment, then required | Test-mode charge, failed charge, and cancel or refund path read back from the processor. No live card data in logs. |
| 11 | Email deliverability | N/A allowed unless the product sends mail, then required | A test message to a mailbox you control arrives (not junk-only). SPF, DKIM, and DMARC for the sending domain are present (lookup plus date). |
| 12 | Mobile | Required if there is a UI; N/A allowed if there is none | Attach the house-rules phone-width shots (before and after at two common phone widths, fake data). Do not restate that standard here. |
| 13 | Speed | Required if there is a user-facing page or API; N/A allowed for a non-interactive batch ship | One measured load or health path with a time (command and result). "Feels fast" is not proof. |
| 14 | Search indexing | N/A allowed. Required only when the owner has cleared a public, indexable site | Title, description, and robots or canonical match the intent (index or noindex). Private-network or auth-walled products should be N/A or explicitly noindex. |
| 15 | Analytics | N/A allowed (default is none; see quality law, private by default). If analytics exist, they must be owner-cleared | Either N/A with reason, or the owner-cleared tool name plus a check that pages make no unexpected third-party calls (trackers, remote fonts, CDNs). |
| 16 | Privacy policy | Required when the product is public or collects personal data from anyone other than the owner; N/A allowed for a private, single-user, private-network tool that does not send personal data out | A reachable, dated policy page covering what is collected and who it is shared with. |
| 17 | Contact path | Required when the product is public or accepts user reports; N/A allowed for a private single-user tool | A working contact link or address, opened or tested in this run, that reaches the owner. |
| 18 | Rollback plan | Required | Written steps to revert this ship (previous sha, pinned image, or restore command). For a data-changing ship, a tested rollback or restore. Use the product's existing rollback runbook when one exists; do not write a second one. |
| 19 | Full-history secret scan | Required | Row 2 covers only the current tree; a deleted file can still hold a key in an old commit. Scan every commit reachable from the ship sha (all parents, including merged branches) with the existing release-gate tool if it supports history, otherwise the repo's documented equivalent, output redacted. Report hit counts, paths, and commit shas only, never values. One hit is a FAIL until the key is rotated (if it was ever real) and the scan is clean, or the owner records an OK that it is a documented false positive. |
| 20 | Live logged-out, second-user, and role-denial tests | Required if the product has login or more than one role; N/A allowed for a single-user tool with no auth | Live HTTP requests against the running app (or a production-like private staging), not a code review, fake data only: (a) logged out, every private page and API the ship exposes is rejected (cite status codes); (b) as a second test user, the first user's objects cannot be read, edited, or deleted by changing an id in the URL or body (one attempt per sensitive object type the ship adds or touches); (c) each role is denied the surfaces it is out of scope for. Extends row 3. |
| 21 | Deployed-bundle and live-config secret check | Required if the ship has a built frontend, published image, or public HTML/JS/CSS; N/A allowed for a server-rendered app with no client bundle and no published image config | Scan the artifact that will actually run (image config, collected static files, built JS) for inlined keys, tokens, and private URLs, including env vars baked into a client bundle at build time. Then open the live URL logged out and confirm the same. A clean repo or local tree is not proof. Extends row 1. Report flag names and on/off only. |

## Result

All required rows PASS, and every N/A has a reason, or the launch stays Draft. Report the table, the ship sha or artifact, and the proofs.
