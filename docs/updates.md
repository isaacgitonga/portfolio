# Keeping the site up to date

How an update is found, made and put live. `AGENTS.md` says who decides (Ship or Ask) and what must stay out of this public repo; this file says where to look and what it changes.

## From Atlas
Compare what Atlas says now with what the site says now. Don't go by commit history: a missed run would miss a change.

| When this changes in Atlas | It affects | |
| :--- | :--- | :--- |
| `Positioning.md`, the line and who it's for | Home (`Hero.astro`, `index.astro`), the default description in `Layout.astro`, About | Ask |
| `Positioning.md`, voice | Any page, form or email using a phrase it rules out | Ask |
| `Positioning.md`, services | Which files are in `src/content/services/`, and so Services, Home, the footer and the inquiry form | Ask |
| `Positioning.md`, pricing | Any price on the site | Ask |
| `Positioning.md`, proof | `published` in `src/content/projects/*.json`, and so Work | Ask |
| `Positioning.md`, brand | Title, email, links, footer: `src/app.config.ts`, `Layout.astro`, `Hero.astro`, About, `src/actions/`, `src/emails/` | Ask |
| A note in `services/`, public sections | The matching `src/content/services/*.json` | Ship if the service is already on the site, otherwise Ask |
| A note in `projects/`, status or link | The matching `src/content/projects/*.json` | Ask for status; Ship for a wrong link |
| A decision about the site in `Decisions.md`, or under "Decisions" in a `meetings/` note | Whatever it names | Ask |

**A service note is ready to copy when** its `status` is `active`, it has the public sections listed in the [field table](plans/2027-01-overhaul-inputs.md#service-content-and-schema), and nothing on them says draft. Copy those sections word for word. If the wording needs changing, it changes in Atlas first, by Isaac. Never copy the pitch, prices, scope notes or next steps.

Don't open `clients/` or `reviews/`: no update needs them.

## Not from Atlas
| Where to look | What counts | |
| :--- | :--- | :--- |
| The live site | A link that goes nowhere, an image that doesn't load, a page that errors, a typo | Ship |
| Vercel | A failed production build, a runtime error, an inquiry email that didn't send | Ship if the fix doesn't change what visitors see, otherwise Ask |
| A shown project's own repo | It launched, moved or changed stack | Ship for a link or stack, Ask for status |
| Dependencies | A security fix that affects this site | Ask |
| Isaac's portfolio backlog | An item he has said to start | Ask |
| Isaac, in his own words | Whatever he asked for | His ask is the yes |

## Each run
1. Read the Atlas notes above and the site as it is on `main`.
2. Skip anything already in an open pull request, or turned down in `overrides.md`.
3. Put all Ship changes in one pull request, and each decision Isaac has to make in its own.
4. On a scheduled run, stop there: with nobody around, nothing is merged. Otherwise finish as `AGENTS.md` says under Git.
5. Tell Isaac what went live and what waits for him, a line each. If nothing changed, say nothing.

## Until the overhaul is live
The overhaul (due 22 January 2027) rebuilds what most of the Atlas table covers. Until it ships, an Atlas change it already covers is input for the overhaul, not an update. Two kinds still go ahead now: taking off something Atlas says shouldn't be shown, and everything under "Not from Atlas". Delete this section when the overhaul goes live.
