---
title: UPDATE_PROTOCOL
role: maintenance rules
updated: 2026-06-17
---

# UPDATE_PROTOCOL — Keeping This Vault Current

Every session follows these rules (pointed to from [[CLAUDE]]). The vault is only useful if it stays true.

## When to update

Update the moment any of these happens in conversation:
- A **fact changes** (role, employer, living situation, relationship status…).
- A **number moves** (stipend, savings, CPF, debt, sleep/recovery stats…).
- A **project, goal, or commitment** starts, ends, or shifts.
- A **new goal, priority, person, or interest** appears.

## How to update

1. **Find the single owning note** via [[INDEX]] (each fact lives in exactly one note).
2. **Rewrite that note in place** — edit the real content, don't append "update" notes or create duplicates.
3. **Bump the `updated:` date** in that note's frontmatter to the current date.
4. **Keep the `Related` links accurate** — add `[[wiki-links]]` for any new connections; remove dead ones.
5. **If a brand-new topic appears**, create a new note in the right area folder, give it a `Related` section with `[[wiki-links]]` immediately, and add it to [[INDEX]] (both the routing table and the by-area list).
6. **Tell Dharshan in one line** what changed. Example: *"Updated [[Finances]]: CPF ~$4k → ~$5k, bumped date."*

## Hard rules

- **Never store the same fact in two places.** Cross-reference with `[[wiki-links]]` instead.
- **Wiki links only**, never markdown paths — the Obsidian graph depends on it.
- **[[INDEX]] must link to every note** so the graph stays connected with INDEX at the center.
- **Numbers stay as ranges** unless Dharshan says otherwise.
- **Don't assume.** If something is unclear or inferred, ask or mark it clearly (e.g. "confirm").

## Related
[[INDEX]] · [[CLAUDE]]
