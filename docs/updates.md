# Keeping the site up to date

Where updates come from and which files they touch. `AGENTS.md` has the rules for making them.

## From Atlas

Compare what Atlas says now with what the site says now. Don't go by commit history: a missed run would miss a change.

| When this changes in Atlas | It affects |
| :--- | :--- |
| `Positioning.md`, the line and who it's for | Home (`Hero.astro`, `index.astro`), the default description in `Layout.astro`, About |
| `Positioning.md`, voice | Any page, form or email using a phrase it rules out |
| `Positioning.md`, services | Which files are in `src/content/services/`, and so Services, Home, the footer and the inquiry form |
| `Positioning.md`, pricing | Any price on the site |
| `Positioning.md`, proof | `published` in `src/content/projects/*.json`, and so Work |
| `Positioning.md`, brand | Title, email, links, footer: `src/app.config.ts`, `Layout.astro`, `Hero.astro`, About, `src/actions/`, `src/emails/` |
| A note in `services/`, public sections | The matching `src/content/services/*.json` |
| A note in `projects/`, status or link | The matching `src/content/projects/*.json` |

**A service note is ready to copy when** its `status` is `active`, it has the public sections in the [field table](plans/2027-01-overhaul-inputs.md#service-content-and-schema), and nothing in them says draft. Copy those sections word for word. Wording changes start in Atlas.

Don't open `clients/` or `reviews/`: no update needs them.

## Not from Atlas

- **The live site:** broken links, missing images, pages that error, typos.
- **Vercel:** a failed production build, a runtime error, an inquiry email that didn't send.
- **A shown project's own repo:** it launched, moved or changed stack.
- **Dependencies:** a security fix that affects this site.

## When checking for updates without a specific request

1. Skip anything already in an open pull request, or turned down in a closed one.
2. Put small repairs in one pull request, and each change that needs a decision in its own.
3. Tell Isaac what's waiting for him, a line each. If nothing changed, say nothing.

## Until the overhaul is live

An Atlas change the overhaul already covers is input for the overhaul, not an update. Two kinds still go ahead: taking off something Atlas says shouldn't be shown, and everything under "Not from Atlas". Delete this section when the overhaul goes live.
