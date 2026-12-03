---
name: documentation
description: Write documentation a reader can act on — in-code comments, READMEs, guides, reference, ADRs — with the placement, synchronization and verification that keep it true. Use when adding TSDoc or PHPDoc, writing or updating a README, tutorial, how-to, explanation or reference page, documenting an API, schema, CLI or config, or recording a decision. Don't use it for marketing copy, release announcements, or prose style editing.
license: MIT
metadata:
  author: didacrios
  version: 2.1.0
---

# Documentation

Documentation earns its place when a reader finishes a task or checks a fact with it. Treat a document as a set of claims about the code: every claim traceable to the implementation, placed where the project already keeps that kind of document, and updated in the same change as the code it describes.

## When to activate

- Writing or updating in-code documentation: TSDoc, PHPDoc, JSDoc, docstrings.
- Adding or changing a README, tutorial, how-to, explanation, or reference page.
- Documenting an API, schema, CLI, configuration option, or environment variable.
- Recording a decision (ADR) or a changelog entry.
- Auditing docs against the code: "the docs say X, the code does Y".
- Reviewing a change that adds or alters a public surface.

## Who executes this

This skill carries the process. It cannot enforce the boundary around it, so pick the strongest executor available and say which one you used when it is not the first.

1. **The harness has a documentation agent** (`technical-writer`, usually behind a `/docs` command). Hand it the objective. Its definition pins writes to documentation files, which this skill cannot do.
2. **No such agent, but the harness can spawn subagents.** Dispatch one with [`agents/technical-writer.md`](./agents/technical-writer.md) as its prompt — installed beside this skill at `<skills root>/documentation/agents/technical-writer.md`. It is the same contract without the harness frontmatter and the repo-specific loader section: hard rules, pre-edit checklist, health checks, coverage audit, result shape. Grant it write permission when you dispatch it — the file cannot enforce that.
3. **Neither.** Apply that file's rules yourself. They are then instructions rather than enforcement — do not report a docs-only guarantee you were unable to make.

## Core concepts

- **Why, not what.** A comment explains the decision the code cannot show; it never restates the statement below it.
- **Placement is a lookup, not a judgement.** The project already answers "where does this kind of document go". Find that answer before creating a file.
- **Docs ship with the code.** A doc updated in a later commit was wrong in between.
- **Source-verified.** Read the implementation before describing it. An unread behaviour is a guess with Markdown around it.
- **One home per fact.** Two copies of the same truth is one copy plus one future contradiction.
- **Reference by path, not by repetition.** Link the decision, the plan, the commit. Do not paste it.

## Process

1. **Discover the convention before writing.** Read the docs tree, its index or README, and any placement rule the project keeps (`docs/README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `.cursor/rules/`). Capture the folder, the filename pattern, the front matter, and the language already in use.
   *Done when:* you can name the file or rule that says where this document belongs — or you state that no convention exists, and say where you put it and why.
2. **Trace every claim to its source.** Open the implementation of what you are about to describe: the function, the config read, the CLI parser, the schema, the migration. Keep the paths you read.
   *Done when:* each claim you plan to write has a file you actually read behind it, and nothing is documented from memory.
3. **Choose the type, then the place.** Pick the reference type first (tutorial, how-to, reference, explanation) or the record type (decision, plan, runbook, changelog entry), then the folder from the placement table. Match the existing filename pattern.
   *Done when:* the file sits where the project's convention assigns that type, and an existing document of the same type reads like a sibling.
4. **Draft for scanning.** Answer first, context after. Progressive disclosure: happy path, then edge cases, then references. Tables and checklists over paragraphs. One idea per section. A runnable example instead of a description of an example.
   *Done when:* a reader gets the answer from the first screen and can run the example without asking a question.
5. **Synchronize everything the change touches.** Update the doc in the same change as the code, and sweep the surfaces that go stale together: parameters, defaults, environment variables, CLI flags, error messages, screenshots, diagrams, examples, tables of contents, index entries, and inbound links from other docs.
   *Done when:* `git diff` shows the document and the code in one change, and no sibling document still describes the old behaviour.
6. **Cross-reference against the code.** Verify each documented symbol, signature, option, default, and path with `rg`/`grep` or code intelligence. A mismatch is a defect: fix it, or report it with the file and line that proves it.
   *Done when:* every identifier you wrote exists in the tree exactly as written, and you have listed the ones that did not.
7. **Validate and report.** Check that relative links resolve, code fences are balanced and language-tagged, headings and tables of contents agree, and examples parse. Run the project's documentation checks when it has any. Report the commands and their results, never "looks good".
   *Done when:* the report separates `Checked:` — what ran, how, and what came back, failures included — from `Not run:` — what you could not run, and why. A report with no `Not run:` line is claiming a complete verification; only write one when that is true.

## Placement

The project's own map wins; follow it even where this table would say otherwise. When the project has no map, use this default and say that you chose it.

| The reader wants | Type | Default home |
|---|---|---|
| To learn by doing, on a first run | Tutorial | `docs/tutorials/` |
| To finish one task | How-to | `docs/guides/` |
| A fact: fields, flags, endpoints, schemas | Reference | `docs/reference/` |
| To understand why the system is this way | Explanation | `docs/architecture/` |
| To know why one decision was taken | Decision record | `docs/architecture/adr/YYYY-mm-dd-adr-<slug>.md` |
| To operate, deploy, migrate, recover | Runbook | `docs/` root |
| What changed between versions | Changelog | `CHANGELOG.md` |

Refuse the weak fits: a contributor or git convention filed under operations, a staff how-to filed under architecture, a feature plan outside the planning folder, a one-off domain note at the docs root.

## In-code comments

- Explain the decision: the constraint, the workaround, the reason for the odd ordering. If the code already says it, delete the comment.
- Write in the language the neighbouring files use; keep identifiers in English.
- TypeScript: TSDoc on exported contracts, generics, and non-obvious unions.
- PHP: PHPDoc, with `@throws` for every exception the call chain can raise.
- Python, Go, Rust: the language's own docstring convention, same rules.
- No prose docblocks restating a signature. PHPDoc exists for tooling contracts (`@param`, `@return`, `@throws`, `@phpstan-type`).

## Coverage: when the change is a feature

- README statement of what it is and who it is for
- One runnable usage example
- CHANGELOG entry under the right version and category
- ADR when the change settles a boundary, a contract, or an irreversible trade-off
- Reference entry for every new exported symbol
- Setup, migration, and configuration docs updated when the change touches them
- Index or table of contents updated — a document nobody links to is a document nobody finds

## Anti-patterns

| Smell | Why it hurts | Instead |
|---|---|---|
| Restating the code | doubles maintenance, ages instantly | explain the decision |
| The same fact in two files | one copy will drift | one home, link the other |
| Docs updated "later" | wrong in between | same change as the code |
| Orphan TODO in prose | reads as unfinished intent | open an issue, link it |
| Index not updated | unreachable | add the entry in the same change |
| Example never run | teaches a broken call | run it, or mark it untested |

## Examples

**Good inline comment (why):**

```typescript
// Retry up to 3 times because the payment gateway occasionally returns
// transient 503 errors during high-traffic windows.
const result = await retry(3, () => gateway.charge(amount));
```

**Bad inline comment (what):**

```typescript
// Charge the amount using the gateway
const result = await gateway.charge(amount);
```

**Good verification report:**

```text
Checked: 14 relative links (all resolve), 6 fences (balanced, tagged),
`docs/README.md` index (+2 entries). Cross-referenced 9 identifiers against
src/ — 1 mismatch: docs said `MAX_RETRIES=5`, code has 3 (fixed).
Not run: link checker — project has none configured.
```

**Bad verification report:**

```text
Documentation updated and looks good.
```

## Guidelines

1. Explain **why**, never **what** — the code already shows what.
2. Find the project's placement rule before writing; never invent a second layout.
3. Read the implementation before writing about it, and keep the paths.
4. Update the doc in the same change as the code.
5. Cross-reference every identifier you document; fix or report each mismatch.
6. Apply Diátaxis: one document, one purpose, one reader.
7. Update the index or table of contents in the same change that adds a document.
8. Prefer a link over a copy when the fact already lives somewhere else.
9. Report the checks you ran and their results; never claim verification you did not perform.
10. Never document a secret, a credential, or real personal data.

## Related skills

Optional companions, each installed separately. If one is not present, apply its rules manually.

- [`recursive-exploration`](../recursive-exploration/SKILL.md) — trace consumers before describing behaviour.
- [`typescript-standard`](../typescript-standard/SKILL.md) — TSDoc conventions.
- [`php-standard`](../php-standard/SKILL.md) — PHPDoc conventions.
- [`code-review`](../code-review/SKILL.md) — review findings format, when the docs are the thing under review.
