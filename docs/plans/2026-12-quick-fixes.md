# Plan: quick fixes before the overhaul (December 2026)

**Status:** for Isaac's review · **Written:** 23 December 2026 · **Branch suggestion:** `fix/quick-pass` off `develop`

## Why this exists

Isaac settled a new positioning for the site in a branding and positioning session (14–23 December 2026). The full overhaul is due 22 January 2027 and starts from a planning session in January. Until then, the live site makes claims that can't be backed and carries prices and services that are going away. Leads can open the site any day, so these come off now, in one small pass.

**This pass removes and corrects. It does not redesign.** No new sections, no new copy beyond the exact replacements written below, no schema redesign, no restyle. Everything else waits for the overhaul.

## Authority

This plan is Isaac's direct instruction under `AGENTS.md` §3 and §6. It authorises the changes listed here to `Hero.astro`, `index.astro` and the other files named, **and nothing else on the homepage**. Where a replacement isn't written out below, delete rather than rewrite. If a change seems to need new wording, stop and list it in the PR description for Isaac instead.

Don't use the old Atlas (`~/DevStudio/atlas`) for this pass: it's archived and its positioning is superseded. This plan is the source.

## Changes

### 1. Prices
- `src/pages/inquiry.astro`: remove `<PriceTiers />` and its import. Delete `src/components/PriceTiers.astro` (dollar brackets: "Under $2,500", "$2,500 - $10,000", "$10,000 - $25,000+").
- Every `src/content/services/*.json`: remove `pricing.startingFrom` (values are dollars read as numbers). The schema field is already optional; leave the schema as is.
- Decision behind it: no prices on the public site for now.

### 2. Claims that read as measured results or guarantees
- `src/components/Hero.astro`: remove `<TelemetryConsole />` and its import, and delete `src/components/TelemetryConsole.astro` ("Idempotency: Strict 100%", "Double-Charge Risk: 0%", "< 4ms", "Zero Data Leakage Guarantee"). If removing it leaves the hero layout broken or lopsided, keep the layout working with the smallest change (for example, let the text column take the full width) and note what you did in the PR.
- `src/components/Hero.astro`: remove the 12-hour response block (the `hero-sla` div with "Guaranteed personal response within 12 hours of submission.").
- `src/components/react/InquiryForm.tsx`: replace "You can expect a response within 12 hours." with "I'll reply within one working day."
- `src/components/Hero.astro`, the payments pillar description: replace "Transactional outbox patterns, async checkout engines, and zero double-charging guarantees." with "Transactional outbox patterns and async checkout engines."
- `src/components/FeaturedArchitectureSpec.astro`: replace the "IDEMPOTENCY: GUARANTEED" label with "IDEMPOTENT"; in the row-level security summary, replace "Guarantees zero data leakage across customer contexts using" with "Isolates customer data using".
- `src/pages/index.astro`: replace "Fixed-scope outcomes designed to guarantee data correctness, system isolation, and operational resilience." with "Fixed-scope outcomes designed for data correctness, system isolation, and operational resilience."
- `src/content/services/06-deterministic-rag-agent-integration.json` and `09-ai-business-automation.json`: remove the word "zero-hallucination" from `summary` ("Build hybrid RAG pipelines, …"; "Replace manual operational labor with document extraction pipelines, …").

### 3. Services with no work behind them
- Delete `src/content/services/07-technical-candidate-vetting.json` and `08-technology-roadmap-fractional-cto.json` (git keeps them).
- Remove anything that points to them: check `src/components/ServiceList.astro`, `src/constants/inquiryCategories.ts` (the `fractional-cto-leadership` category) and any links. If removing an inquiry category would break the form or the schema enum, keep the enum value and only hide it from the form's options; say which in the PR.
- `src/content/services/05-architectural-risk-auditing.json` stays for now (parked in the overhaul, not removed in this pass).

### 4. Stale internal packages
- Every `src/content/services/*.json`: remove `techStack.internalPackages` (the `@core/...` packages no longer exist). Leave `communityTools`. The 404 and 500 pages' `@core/portfolio` joke lines can stay.

### 5. Wrong link
- `src/content/services/06-deterministic-rag-agent-integration.json`: remove `articles.architecture: ["asynchronous-payment-checkout"]` (it points to the payments article). If `articles` is then empty, remove the key.

### 6. Copy that contradicts the AI service
- `src/content/services/09-ai-business-automation.json`: the AI offer now uses n8n, Make or Zapier where they fit, so the copy can't call them fragile.
  - `problem.headline`: replace "Manual Ops Labor & Fragile Zapier Hacks" with "Manual Ops Labor & Workflows That Fail Silently".
  - In `problem.points`, replace "Fragile low-code Zapier hacks failing silently and producing hallucinated data." with "Automations that fail silently and nobody notices until a customer does."

### 7. Title
- Replace "Principal Architect & Systems Consultant" / "Principal Architect" / "Principal Architect & Technical Consultant" with **"Software Engineer"** in:
  - `src/layouts/Layout.astro` (default title → "Isaac Gitonga | Software Engineer")
  - `src/pages/index.astro` (title → "Isaac Gitonga | Software Engineer")
  - `src/pages/about.astro` (description: "…of Isaac Gitonga, software engineer."; the heading span → "Software Engineer")
  - `src/components/Hero.astro` (the title line)
  - `src/emails/InquiryEmail.tsx` and `src/emails/InquiryConfirmationEmail.tsx` signature lines

### 8. Email address
- Replace `advisory@isaacgitonga.com` with `hello@isaacgitonga.com` in `src/app.config.ts`, `src/actions/index.ts` and both email templates.
- **Blocker:** only once Isaac confirms hello@ is set up and receiving. Until then, leave this item out of the PR and say so in its description.

### 9. Government service portal
- Remove `src/content/projects/government-service-portal.json` from the Work page (delete the file; git keeps it) and anything linking to it. It's marked "In Active Development" and it isn't being worked on. Leave its images in place.

## Not in this pass (the overhaul does these)
New headline and subline, the three-service lineup, the Architecture page and articles coming off, the arena app's story, WhatsApp contact button, the form's new fields, schema changes (KES, pricing models, audience, examples), restyling, and updating `AGENTS.md` §5–§6 to the new positioning.

## Done when
- `pnpm run build` passes.
- A search of `src/` finds no `$` price figures, "Principal Architect", "zero-hallucination", "12 hours", "Strict 100%", "Double-Charge Risk", `internalPackages` or `startingFrom` values, and no references to services 07 and 08 or the government portal.
- One entry in `docs/overrides.md`: 23 December 2026 · site-wide quick pass · claims, prices and two services removed ahead of the overhaul · reversed only by the overhaul itself.
- The PR description lists every file changed, anything skipped or judged differently, and any wording that needs Isaac.
