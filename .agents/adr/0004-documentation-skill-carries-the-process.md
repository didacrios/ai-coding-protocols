# 0004 — The documentation skill carries the process, the agent carries the contract

- **Status:** Accepted
- **Date:** 2026-12-02

## Context

`skills/documentation` (v1.1.0) described what good documentation is: Diátaxis, "why not what", source-verified, no duplication. It did not describe what to do. An agent that loaded it knew the vocabulary and still had to invent the workflow, so the workflow lived elsewhere — in `catalog/agents/technical-writer.md`, in each project's `AGENTS.md`, and in whatever the model happened to remember.

Three consequences showed up in practice:

- The two files drifted. The skill hardcoded `/docs/` as the destination for system documentation; projects that keep plans, ADRs, guides, runbooks and reference in separate folders had to override it in every project-specific instruction.
- Placement was treated as a judgement call, so a document could land in an architecturally plausible folder that the project's own index did not recognise, and nothing linked to it.
- Verification was a single bullet ("ensure links are valid"). Nothing forced the agent to run a check and report the result, so "documentation updated and looks good" was an acceptable closing report.

`catalog/agents/technical-writer.md` already carried the right contract (docs-only edits, doc-sync, cross-reference, coverage audit, result contract), and `catalog/commands/docs.yaml` already bound `/docs` to it. What was missing was the process those two could point at.

## Decision

Keep the split, and make it explicit:

- **`skills/documentation` owns the process.** Seven steps, each closed by a `Done when:` line, plus a generic placement matrix (intent → type → default home) that defers to the project's own map, a doc-sync sweep, a cross-reference step, and an anti-pattern table.
- **`catalog/agents/technical-writer.md` owns the contract.** Hard limits (docs only, no secrets, no silent scope), the pre-edit checklist, the health checks, the coverage audit, and the result shape. It names the skill by path and tells the agent to apply the steps by hand if the skill is not installed.
- **`catalog/commands/docs.yaml` binds `/docs` to that agent**, with a description that says it also syncs and audits.
- **`skills/documentation/agents/technical-writer.md` carries the contract into the skill.** A hand-maintained copy of the agent's contract sections — hard rules, pre-edit checklist, health checks, coverage audit, result shape — with the harness frontmatter and the tool allowlist stripped, because neither survives installation. `SKILL.md` names it by relative path and says when to use it: the harness agent when one exists, a subagent driven by this file when it does not, and the file's rules applied by hand when neither is available.

The agent does not restate the seven steps, and `SKILL.md` does not restate the contract. It ships the contract's portable copy instead — a deliberate, single exception to "one home per fact", because a standalone install would otherwise lose the docs-only rules entirely. The copy is written by hand rather than generated so `skills/` keeps no build dependency on `catalog/`; `scripts/catalog.test.mjs` fails when the two disagree. That test also pins the parts a section comparison cannot see: no repository-internal path anywhere in the copy (the ADR 0001 rule), a resolvable pointer to the skill, and the link from `SKILL.md` to the copy.

The copy is what a dispatched subagent receives, so it must not carry a weaker version of a rule than the process file beside it. The catalog agent's `Coverage` list and its doc-sync sweep were aligned with `SKILL.md` in the same pass — same ADR threshold, same setup/migration/configuration scope, same `tables of contents` entry — and the copy inherits them through the guard rather than through a second edit.

## Consequences

- A project installing only the skill gets a usable process **and** the contract, shipped beside it as `agents/technical-writer.md`. What it loses is enforcement — no tool allowlist, no edit permissions — not the rules.
- Two copies of the contract now exist. The test in `scripts/catalog.test.mjs` is the only thing keeping them aligned: a change to one without the other fails `make test-catalog`.
- The copy reaches an installed skill. `npx skills add` copies a skill's whole directory: verified against a local source, where `agents/technical-writer.md` landed at `.agents/skills/documentation/agents/technical-writer.md`, and against the published `plan-diagram`, where `assets/skeletons.md` landed. The design does not depend on an unverified CLI behaviour.
- Duplication drift is guarded, not eliminated. A rule that belongs to both files — a coverage threshold, a sweep surface — has to be edited once at the canonical source and mirrored. For those two rules the guard runs in both directions: the copy matches the catalog agent byte for byte, the copy's `Coverage` list matches `SKILL.md`'s byte for byte, and the copy's doc-sync sweep must cover the same surfaces as the one in the skill's process step. Identical wording is a precondition, not a preference: with two acceptable wordings the test cannot tell which one is right, so it requires one.
- Placement is no longer hardcoded to `/docs/`. The skill is installable unchanged into a project that keeps plans in `docs/planning/` and ADRs in `docs/architecture/adr/`.
- The verification report is now a required deliverable with a shape (`Checked: … / Not run: …`), which makes a hollow "looks good" recognisable in review. It is required in two places, not just illustrated: step 7 of the skill closes on the two labels, and the agent's `Result` contract asks for both lists — so a run that skips the link check has to say so in writing.
- `skills/documentation` goes to 2.0.0 — sections moved and the activation description changed, so a reader upgrading from 1.x is reading a different document — and then to 2.1.0 when the contract copy landed, because an installed skill gained a file and a section that tell it how to be executed.
- The agent body grows by one section and stays shorter than the skill. If it starts repeating the skill's steps, the drift this ADR fixes is coming back.
