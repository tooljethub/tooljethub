# Agent Power Routing — ToolJet Hub — GitHub Profile

How an AI agent should work in this repository (GitHub profile and capability index for ToolJet Hub): plan first, use only
the role the task needs, verify before shipping, and keep every public claim
honest. This guide is plain Markdown, so any agent that reads repository
instructions can follow it — including Muse, Claude Code, Antigravity, Gemini CLI, Cursor, Codex, GitHub Copilot and Windsurf. Naming a platform here
means the Markdown is usable there, not that this project is built with it.

## Plan before code

No file is edited before there is a short written plan. A plan names the goal,
the files that will change, what could break, and how the result will be
checked. Small task, small plan — but never no plan.

## The loop: Discuss, Plan, Execute, Verify, Ship

1. **Discuss** — restate the task in your own words and surface unknowns
   before touching anything. Ask only what the repository cannot answer.
2. **Plan** — write the steps, the files, and the acceptance check for each
   step. Keep the plan where the next agent can find it.
3. **Execute** — make the smallest change that completes one step. One
   writer at a time on any shared file; never edit the same file in parallel.
4. **Verify** — run the check named in the plan and read the result back from
   the real surface (the file, the page, the live repository), not from your
   own summary. A change is done when evidence says so.
5. **Ship** — commit with a message that says what changed and why, then
   record the outcome so the next session starts from facts.

Keep two working notes current while you work: `STATE.md` (where the work
stands right now: done, in progress, blocked, next step) and `CONTEXT.md`
(the durable facts: decisions made, constraints, links, and why). Update
`STATE.md` at every hand-off; promote only proven facts into `CONTEXT.md`.

## Role routing: only the role the task needs

Pick the smallest role that fits, and hand off explicitly when the work
changes kind. Do not run every role on every task.

| Role | Use it when | Output |
| --- | --- | --- |
| Planner | The task is vague, large, or touches shared files | Written plan with acceptance checks |
| Researcher | Facts, keywords, or competitor behaviour are unknown | Sourced notes, no invented numbers |
| Builder | The plan is clear and files must change | Small, reviewable diff |
| Tester / QA | Anything user-visible changed | Evidence: test run, screenshot, or read-back |
| Reviewer | Before merge, or when a diff is risky | Approve / warn / block with reasons |
| SEO, AEO and GEO editor | Public text, headings, FAQs or metadata change | Answer-first text a search or answer engine can quote |
| Release | Shipping, tagging, or announcing | Commit, changelog note, verified links |

## Full-power menu

Use the strongest tool the task actually needs — and only that one:

- **Read first:** repository docs, `AI-RULES.md`, and the files you will touch.
- **Search:** code search inside the repo; web search for facts you cannot
  verify locally. Cite what you rely on.
- **Build and test:** run the project's own checks; add a check when a bug
  shows a gap.
- **Browser check:** open the real page when the change is visual or live.
- **Pull-request review:** CodeRabbit is configured in `.coderabbit.yaml`;
  it reviews pull requests when the CodeRabbit app is installed on the
  repository. Treat its comments as a reviewer to answer, not as orders.
- **Secret scan before every push:** grep the exact files being pushed for
  keys, tokens and passwords. Report file, line and pattern only — never the
  value. A real secret blocks the push.

## Selective skill discovery

Before inventing a workflow, search the available skill and connector
catalogues for one that already fits. Load only the matching skill, read it
fully, and follow it. Never install or run a third-party skill blind: check
its source, licence and what it executes first, and prefer a small local
adaptation in your own words over copying code you have not reviewed.

## SEO, AEO and GEO rules for public text

- **Answer first:** headings and opening lines state the answer plainly, so
  search engines (SEO), answer engines (AEO) and generative engines (GEO) can
  quote them without guessing.
- **One topic per page or section,** with descriptive headings and internal
  links to the related repositories and live tools.
- **Keywords belong in real sentences.** No keyword stuffing, no hidden text,
  no doorway pages.
- **No invented proof:** never publish a statistic, ranking, traffic figure
  or result that was not measured. No promise of ranking, virality or income.
- **`llms.txt`** at the repository root gives AI crawlers a short, honest map
  of what this project is and where the important pages live. Keep it in sync
  when links change.

## Repository guardrails

- **Capability menu, honestly labelled:** this profile lists what ToolJet Hub actually builds and maintains — free calculators, embeddable widgets, SEO/AEO/GEO agent skills and automation playbooks. It does not claim a stack, team size or user count that cannot be verified.
- **No fake proof:** no invented stars, downloads, traffic, revenue or ranking claims anywhere on the profile or in linked docs.
- **English public text:** everything a visitor can read is in English.
- **One link, one destination:** every repository link must resolve and describe the repository it points to. Re-check links when a repository is renamed.

## Frequently asked questions

### What is ToolJet Hub?

A free suite of 200+ online calculators for business, marketing, finance, health and math at https://tooljethub.com, with no sign-up.

### Can AI agents use these repositories?

Yes. The guides are plain Markdown, so agents that read repository instructions can follow them; ToolJet Hub also exposes a free read-only MCP server for calculator search and calculation.

### Where do I start?

Use the live calculators at tooljethub.com, embed a widget from the widget repositories, or read the agent-skills repositories for SEO/AEO/GEO workflows.
