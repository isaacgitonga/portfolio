# AGENTS.md

Rules for AI agents working on isaacgitonga.com, Isaac Gitonga's portfolio and services site. `CLAUDE.md` is a symlink to this file: edit this one.

**How it works:** Isaac says what he needs. You make the change on a branch, check it and open a pull request. He reviews and merges it.

## Where the truth lives

| Question | Source |
| :--- | :--- |
| What the site says: positioning, services, proof, name, title, contact | Atlas: `Positioning.md` and the notes in `services/` |
| Which pages an Atlas change affects | [`docs/updates.md`](docs/updates.md) |
| How the site is built | The code. [`README.md`](README.md) has the structure and commands |
| Why it's built that way | Git history and pull requests |
| What the overhaul (due 22 January 2027) changes | [`docs/plans/2027-01-overhaul-inputs.md`](docs/plans/2027-01-overhaul-inputs.md) |
| Technical facts about a project shown on the site | That project's own repo |

- Atlas is the private repo `isaacgitonga/atlas`, at `~/atlas` on Isaac's laptop. It's **read-only** from here. Its `AGENTS.md` says which parts record decisions; ideas and open questions there are not instructions. Its `README.md` says where tasks and the build backlog live in Notion.
- If you can't open Atlas, say so and do only the work that doesn't need it.
- Never invent a fact about the business: a service, a price, a result, a client, a date. Read it or ask.
- The site still shows the old positioning until the overhaul. Don't take new wording from it.

## Making a change

1. **An instruction is the go-ahead** to branch, commit, push and open a pull request. Don't ask again for each step. A question or "I'm thinking we should…" is a discussion: change nothing yet.
2. **Ask first only when the answer changes what you build** and neither Atlas nor the code settles it. Otherwise choose, and say what you chose in the pull request.
3. **Wording comes from Isaac or Atlas.** If a change needs new wording, draft it and list it in the pull request for him to approve.
4. **Stay on what was asked.** Mention anything else you notice once, in the pull request.
5. **Run `pnpm run build` once at the end** if you touched anything outside the docs. Look at the changed pages when the change is visible.

## Git

- `main` is live: Vercel publishes it to isaacgitonga.com. Every other branch gets a preview.
- **Features, refactors and everything else** branch off `develop` and open a pull request into `develop`. Large work can be split across several branches off `develop`, each with its own pull request.
- **Fixes to the live site** can branch off `main` and open a pull request into `main`. Once one is merged, open a pull request from `main` into `develop` so `develop` has it too.
- **`develop` goes to `main` by a release, without a pull request**, and only when Isaac says to release. "Merged" or "looks good" doesn't count. To release:
  1. List what's about to go live: `git log origin/main..origin/develop`.
  2. Check that the Vercel build of the latest `develop` commit passed.
  3. Run `git push origin origin/develop:main`, never forced. If it's refused, stop and say why. If `main` has a fix that `develop` doesn't, bring it into `develop` first.
  4. Check the live site once Vercel has published it.
- Name branches by type: `feat/*`, `ref/*`, `fix/*`, `chore/*`, `docs/*` or another prefix that fits.
- **One standalone change per commit**, with small tweaks grouped together. Each commit lands on the base branch as it is, so follow-ups to an open pull request get their own clear commit too.
- **Rebase onto the base branch before opening a pull request**, then run the checks again. If the branch was already pushed, push it with `--force-with-lease`.
- **Never merge a pull request, never push straight to `main` or `develop`, never force-push either of them.** Isaac approves and merges. The one exception is a release.
- **Say in the pull request which merge method to use:** "Rebase and merge" for working branches, "Create a merge commit" for `main` into `develop`. Rebasing that one would give `develop` its own copies of the fixes, and the next release would be refused.
- **Clean up after a merge without being asked.** When Isaac says a pull request is merged, or you find one at the start of a session, switch to its base branch, pull, then delete the merged branch locally and on GitHub, and any worktree made for it. First check that GitHub shows it as merged, that the branch still ends at the pull request's last commit (`headRefOid`), and that it has no uncommitted changes or stashes. If a check fails, leave the branch and say why. Use `git branch -D`: rebased commits get new hashes, so `-d` refuses. Never delete `main`, `develop` or `release/*`.
- The pull request says what changed and why, how it was checked and what needs his decision.

## This repo is public

Anyone can read the code, docs, branch names, commits and pull requests. Never put these in any of them:

- The company's internal code name
- Clients, leads, conversations or proposals
- Prices, targets, income, pitches or scope notes
- Projects or services Atlas keeps off the site
- Isaac's personal number or private email addresses

When the reason for a change is private, the pull request says what changed, and you tell Isaac why in the chat.

## Working with Isaac

- Say so when an idea is weak, and why. Change your mind for a better argument, not for repetition.
- Recommend one option, with what it gives up and what would change your mind. If it's a coin-flip, say that.
- There are no visitor numbers to argue from. Reason from who the site is for (`Positioning.md`), not from "best practice".
- Prefer shipping something defensible over polishing. Go slowly only where it's hard to undo: schemas and page addresses.

## Code

- pnpm only. If it's missing, run `corepack enable pnpm`.
- There's no separate type-check. The build needs both variables in `.env.example`, or it stops with a `CONFIG_ERROR`.
- Pages read from the collections in `src/content.config.ts` rather than holding their own copy. In `architecture`, files starting with `_` are skipped.
- Schemas go in `src/schema/*.schema.ts`, named `ThingSchema`, with `export type Thing = z.infer<typeof ThingSchema>`. Import Zod from `astro/zod`, not `astro:content`.
- Icons come from `@lucide/astro`. Email templates import from `react-email`, not `@react-email/components`.
- Build a thing directly the first time. Extract a pattern the second time.
