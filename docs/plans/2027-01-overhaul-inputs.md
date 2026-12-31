# Overhaul inputs: what the positioning decisions mean for this site

**Written:** 23 December 2026 · **For:** the January planning session and the overhaul due 22 January 2027

The positioning itself (the line, readers, voice, services, pricing policy, proof, brand) lives in Atlas, in `Positioning.md` at the root of `~/atlas`, and in the service notes in `~/atlas/services/`. This file holds only what changes when the site's code changes: pages, fields and calls to action. It is input for planning, not a build instruction: nothing here is implemented until Isaac says so.

## Pages
Keep the pages and the build; change what each page says and who it says it to.

| Page | Today | Planned |
| --- | --- | --- |
| Home | "Engineering the software your business cannot afford to get wrong", telemetry panel, engineering pillars, RFCs | The new headline and subline, the three services as cards (no prices), two or three pieces of real work, one call to action |
| Services | Nine services, dollar prices | Three services, each copied from its Atlas service note, no prices |
| Service pages | Problem, approach, deliverables, tech stack | Same layout, owner language; tech stack in a collapsed "technical details" |
| Work | Five projects | Real work with short outcome stories (problem, what was built, what changed), screens, client quotes where possible |
| Architecture | RFCs and articles | Off the site for now. The January Content Strategy session decides what to keep, rewrite as case studies, or drop; a technical section returns with what survives |
| Automation | How agents are used to work faster | Fold into About, or reuse as the AI integration explainer |
| About | Ethos and background | Isaac, how he works with a business, a photo; "independent" or "freelance" if wanted |
| Inquiry | Dollar price brackets, "Submit System Inquiry" | Short form plus the WhatsApp button |
| Footer | | Nairobi goes here (not in the title) |

## Calls to action and contact
- One main action across the site: **"Talk to me about your business"**, opening WhatsApp with a pre-filled message, on the new business-only number (being set up by 9 January 2027).
- A "prefer email?" link opens the short form: name, business, what you need, how to reach you. It keeps sending through Resend. The owner gets a short confirmation: a reply within one working day, plus the WhatsApp link.
- "Submit System Inquiry" and "Inquire about an Audit" go. The personal number stays off the site.
- Public email: hello@isaacgitonga.com. Left over from the December quick pass: once Isaac confirms the inbox receives mail, replace `advisory@` in `src/app.config.ts`, `src/actions/index.ts` and both templates in `src/emails/`.

## Look
Stays dark. The terminal and telemetry touches go (stats panel, code-style labels, monospace headings). No full restyle: the visual identity is redone with the public name in June 2027.

## Service content and schema
Each Atlas service note holds its public sections word for word, and `src/content/services/*.json` is a straight copy. Wording changes start in Atlas; the JSON is never edited by hand. [`docs/updates.md`](../updates.md) says when a note is ready to copy.

| Atlas section | Field it feeds |
| --- | --- |
| One-liner, in the client's words | `summary` |
| Who it's for | new field (`audience`), or the page intro |
| The problem (3 points) | `problem.headline`, `problem.points` |
| How I solve it (3 points) | `approach.headline`, `approach.points` |
| What you get | `deliverables` |
| Examples | new field (`examples`) |
| Proof | `articles.caseStudies`, links to Work |
| Tools used | `techStack.communityTools` (technical details only) |
| Status and display order | `status`, `displayOrder` |

Prices, pitch and scope traps stay in Atlas only.

Schema changes to plan:
- Add `audience` and `examples`.
- Drop `techStack.internalPackages` (removed from the data in the quick pass).
- `pricing`: no prices are shown, so `startingFrom` stays unused; `pricing.model` values (fixed-scope-audit, turnkey-implementation, fractional-retainer) fit a consultant, so revisit them with the new services, including a project-plus-yearly-care model for websites.
- Service order: Websites, Custom Applications and Heavy Features, AI Integration for Small Businesses.

## Order
1. Websites, Custom Applications and AI Integration notes written in Atlas, public sections in final wording.
2. Schema changes, then the three service files copied in.
3. Home, Services, Work, About and Inquiry rewritten; Architecture and Automation handled as above.
4. `docs/updates.md`: file names checked against the new pages, and "Until the overhaul is live" deleted.
