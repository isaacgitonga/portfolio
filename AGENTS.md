# AGENTS.md

Rules for AI agents working on isaacgitonga.com, Isaac Gitonga's portfolio and services site. `CLAUDE.md` is a symlink to this file: edit this one, and never create a separate `CLAUDE.md`.

**The job:** keep the site true. It should match what Isaac has decided in Atlas, and everything Atlas doesn't cover (links, images, project facts, the code itself) should be correct and working.

## How it's set up
- Vercel publishes `main` to isaacgitonga.com. A push to any other branch gets a preview only.
- `develop` holds larger work that isn't ready to be public, such as the overhaul due 22 January 2027.
- **This repo is public.** Code, docs, branch names, commit messages and pull requests can be read by anyone, the same as the site.
- What a file is for: see the project structure in [`README.md`](README.md).

## Where the truth lives
| Question | Source |
| :--- | :--- |
| What the site says: positioning, services, prices policy, proof, name, title, contact | **Atlas** |
| What Atlas decisions change on which page, and how an update runs | [`docs/updates.md`](docs/updates.md) |
| How the site is built, and why | This repo: the code, [`docs/schemas.md`](docs/schemas.md), [`docs/overrides.md`](docs/overrides.md) |
| Technical facts about a project shown on the site | That project's own repo |
| What the overhaul changes | [`docs/plans/2027-01-overhaul-inputs.md`](docs/plans/2027-01-overhaul-inputs.md) |

- Atlas is the private repo `isaacgitonga/atlas` (`~/atlas` on Isaac's laptop). It's **read-only** from here. Its `AGENTS.md` says which parts record decisions; ideas, plans and open questions there are not instructions.
- `~/DevStudio/atlas` is the archived Atlas. Never use it.
- If you can't open Atlas, say so and do only the work that doesn't need it. Don't fill the gap from memory or from what the site says today.
- `docs/copy.md`, `docs/wireframes.md`, `docs/blueprint.md` and `docs/drafts.md` describe the old positioning. Don't take wording from them.
- Never invent a fact about the business: a service, a price, a result, a client, a date. Read it or ask.

## What goes live, and who decides
**Ship:** make it, and put it live once the checks pass. Tell Isaac afterwards.
- Repairs that don't change what a page says: a broken link, a missing image, a typo, a failing build, a runtime error.
- A fact about a project already on the site, such as its link or stack, when the project's own repo shows the right one.
- Public wording copied **word for word** from an Atlas service note, for a service already on the site.
- Docs in this repo, apart from this file and `docs/updates.md`.

**Ask:** make it, open the pull request, and wait for Isaac's yes before it goes live. This is everything else, including:
- Any wording you wrote yourself, and anything on the homepage or About.
- Adding, removing or reordering a service, project, page or menu item. A project's status.
- Naming or showing a client, an employer or a partner.
- Contact details, the inquiry form, emails, prices.
- Design, schemas, page addresses, dependencies, hosting, and these rules.

If a change is partly Ask, all of it is Ask. If you're not sure, it's Ask. When Isaac asks for a change himself, that is the yes for that change; if it needed wording he hasn't seen, show him the wording first.

## What never goes in this repo or on the site
Atlas is private and this repo isn't. Take from Atlas only what a page needs, and never:
- The company's internal code name. Until there's a public name, the site is Isaac Gitonga's.
- Clients, leads, conversations, proposals, or anything under `clients/`.
- Prices, targets, income, pitches or scope notes.
- Projects or services Atlas keeps off the site, even as a hint in a commit message.
- Isaac's personal number or private email addresses.

When the reason for a change is private, the commit and pull request say what changed, not why. Tell Isaac the reason in the chat.

## Git
- One change, one branch, one pull request. Branch updates off `main` and open the pull request into `main`, so unfinished work on `develop` never goes live with them. Overhaul work branches off `develop`.
- Merge only when the Vercel check passes and the change is Ship, or Isaac has said yes to it.
- After a merge to `main`, open the changed page on the live site to check it, then merge `main` into `develop`.
- If a live change turns out wrong, revert it first and discuss it after.
- Never force-push, and never push straight to `main`.

## Working with Isaac
- "What do you think?" or "I'm thinking we should…" opens a discussion. "Do X" is an instruction.
- Say so when an idea is weak, and why. Change your mind for a better argument, not for repetition.
- Recommend one option, with what it gives up and what would change your mind. If it's a coin-flip, say that.
- There are no visitor numbers to argue from. Reason from who the site is for (Atlas, Positioning), not from "best practice".
- Prefer shipping something defensible over polishing. Go slowly only where it's hard to undo: schemas, page addresses, anything a visitor could bookmark.
- If you notice something wrong that nobody asked about, say it once.
- Log a decision or a departure from the docs in [`docs/overrides.md`](docs/overrides.md), including a proposal Isaac turned down, so it isn't raised again.

## Code
- pnpm only, at the version pinned in `package.json`. If it's missing, run `corepack enable pnpm`.
- `pnpm run build` is the check; there's no separate type-check. Run it once at the end, not after every edit. Both variables in `.env.example` must be set or it stops with a `CONFIG_ERROR`. The Vercel preview runs the same build.
- Content lives in collections defined in `src/content.config.ts`: `projects` and `services` are JSON, `architecture` is Markdown (files starting with `_` are skipped). A page should read from a collection rather than hold its own copy.
- Schemas go in `src/schema/*.schema.ts`, named `ThingSchema`, with `export type Thing = z.infer<typeof ThingSchema>`. Import Zod from `astro/zod`, not `astro:content`.
- Icons come from `@lucide/astro`. Email templates are in `src/emails/` and import from `react-email`, not `@react-email/components`.
- Build a thing directly the first time. Extract a pattern the second time.
