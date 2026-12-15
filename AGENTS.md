# Sprintt playbooks — context for AI tools

This repository holds Sprintt's business playbooks (Sprintt is an AI consulting and web design firm owned by Ricardo Ramirez, Ramirez Digital Ventures LLC d/b/a Sprintt). This file is the one set of instructions for any AI tool working here (Claude, OpenAI Codex, Gemini, or another). `CLAUDE.md` only points here, and there is deliberately no `GEMINI.md` (Google's tools read `AGENTS.md` directly). Keep this file under 22 KB so every tool loads all of it.

## What This Repo Is

Twelve playbooks in `skills/`, one folder each: `SKILL.md` is the step-by-step instructions and `reference.md` is the knowledge-base content it needs (templates, pricing, entity details), so a playbook works by itself.

## Using a playbook, in any tool

1. Find the folder in `skills/` that matches the job (`generate-proposal`, `generate-contract`, `generate-sow`, `generate-nda`, `invoicing-guide`, `discovery-prep`, `client-onboarding`, `financial-review`, `checklist-update`, `write-linkedin-post`, `write-blog-post`, `write-newsletter`).
2. Read its `SKILL.md` and the `reference.md` beside it, then follow the steps: collect the inputs it lists, run its process, and check the result against its quality checks.
3. Where a playbook says "run `/sprintt:<name>`", that means the playbook in `skills/<name>/`. Where it says `$ARGUMENTS`, that means whatever details came with the request.

The repository is also packaged as a Claude Cowork plugin (`.claude-plugin/`, installed with `/plugin install sprinttai/sprintt-plugin`, where each playbook is invoked as `/sprintt:<name>`). That packaging is optional: nothing in a playbook depends on it.

## Knowledge Base Location

The Sprintt knowledge base (source of truth for all business context) lives at:
```
/Users/ricardoramirez/Documents/Projects/knowledge-base/
```

**Before building or updating any skill, read the relevant KB files from that path.** Key files by skill type:

| Skill | KB Files to Read |
|-------|-----------------|
| `generate-nda` | `legal/templates/nda.md`, `legal/defaults.md`, `company/entity.md` |
| `generate-contract` | `legal/templates/consulting-agreement.md`, `legal/templates/design-partner-agreement.md`, `legal/templates/sow.md`, `legal/defaults.md`, `company/entity.md`, `services/pricing.md`, `services/offerings.md` |
| `generate-sow` | `legal/templates/sow.md`, `legal/defaults.md`, `services/pricing.md`, `services/offerings.md`, `company/entity.md` |
| `generate-proposal` | `legal/templates/proposal.md`, `services/offerings.md`, `services/pricing.md`, `services/ideal-client.md`, `company/overview.md`, `brand/guidelines.md` |
| `invoicing-guide` | `company/entity.md`, `company/finances.md`, `services/pricing.md` |
| `discovery-prep` | `operations/discovery-call.md`, `services/offerings.md`, `services/ideal-client.md` |
| `write-linkedin-post` | `marketing/strategy.md`, `brand/guidelines.md`, `company/overview.md` |
| `write-blog-post` | `marketing/strategy.md`, `brand/guidelines.md`, `services/offerings.md` |
| `write-newsletter` | `marketing/strategy.md`, `brand/guidelines.md` |
| `client-onboarding` | `operations/client-onboarding.md`, `operations/workflows.md`, `company/entity.md`, `legal/defaults.md`, `services/pricing.md` |
| `financial-review` | `company/finances.md`, `business-plan/plan.md` |
| `checklist-update` | `business-plan/checklist.md` |

## How to Build a Skill

1. Read the relevant KB files listed above
2. Create `skills/[skill-name]/SKILL.md` — plain instructions any AI tool can follow (no tool-specific commands)
3. Create `skills/[skill-name]/reference.md` — paste the relevant KB content the skill needs at runtime (this is what gets bundled into the installed plugin)
4. Follow the skill template in the KB at `plugin/skills-roadmap.md`
5. Commit and push — the plugin updates for all users on next `/plugin install`

## Skill Invocation

In Claude Cowork, skills are invoked as `/sprintt:[skill-name]` (e.g., `/sprintt:generate-nda`). In any other tool, ask for the playbook by name; see "Using a playbook, in any tool" above.

## Build Order

Follow the wave priority in `/Users/ricardoramirez/Documents/Projects/knowledge-base/plugin/skills-roadmap.md`:
- **Wave 1 (Get Paid):** generate-nda ✅, generate-contract ✅, generate-sow ✅, invoicing-guide ✅
- **Wave 2 (Win Deals):** generate-proposal ✅, discovery-prep ✅
- **Wave 3 (Grow Pipeline):** write-linkedin-post ✅, write-blog-post ✅, write-newsletter ✅
- **Wave 4 (Run the Business):** client-onboarding ✅, financial-review ✅, checklist-update ✅

## Rules

- Never hardcode rates, entity details, or contractual terms in SKILL.md — pull rates from `services/pricing.md`, structural terms from `legal/defaults.md`, and entity info from `company/entity.md`; put them in `reference.md`
- Every client-facing skill must include entity name ("Ramirez Digital Ventures LLC d/b/a Sprintt") in its `reference.md`
- Bump the version in `.claude-plugin/plugin.json` when skills change (MAJOR.MINOR.PATCH)
