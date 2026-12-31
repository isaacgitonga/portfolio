# Decision log

Why things are the way they are in this repo, so a decision isn't undone or argued again by someone who can't see the reason. One log, not two.

Each entry has the date, what it affects, what was decided, and why: what it gives up and what would change it. If nothing would change it, say so.

| Date | Affects | Decision | Why, trade-off and what would change it |
| :--- | :--- | :--- | :--- |
| 2026-08-05 | Services Page (`src/pages/services.astro`) | Simplified Service Cards (Option B) | Removed acute friction and architectural approach bullet lists from index service cards to reduce visual density and improve scannability. Retained deliverables, toolchain chips, pricing anchor, and spec proof links. Full objects preserved in content collections for potential dedicated `/services/[...slug]` pages. |
| 2026-12-23   | Site-wide quick pass (pull request #1) | Claims, prices and two services removed ahead of the overhaul | Removed dollar prices, guarantee and measured-result claims (telemetry panel, 12-hour response promises, "zero-hallucination", "zero double-charging"), services 07 and 08, stale `@core` package lists and the government portal project; title set to "Software Engineer". Trade-off: the homepage hero loses its right-hand visual and the site reads thinner until the overhaul. Reversed only by the overhaul itself (due 22 January 2027). |
| 2026-12-31 | `AGENTS.md`, `docs/` | Agents open pull requests; Isaac merges. Outdated docs deleted | Replaces the "no git operations" and "wait for user command" rules, which made every update manual. Deleted the wireframes, copy, blueprint and drafts (old positioning), `schemas.md` (a copy of `src/schema/` that had drifted) and the finished quick-fixes plan; git history keeps them. Trade-off: even a typo fix waits for a merge. Would change if small repairs pile up unmerged. |
