# Language improvements with architecture meaning preserved

Reviewed 29 October 2026. The active backend and frontend skills use shorter cores, descriptive sections, explained terms and concern-specific references. The acceptance condition is preserved rule meaning, including force and exceptions, rather than identical wording.

## Independent comparison

The review compared each architecture core and all three references against the governing sources retained in `standards/architecture-rules/`, from the pre-language-system revision `fcbd5a9`.

| Skill | Review coverage and correction |
| --- | --- |
| Backend | Checked all original sections: ownership, placement/promotion conditions, dependency permissions, naming exceptions, delivery, locale/configuration, workspace options, migration, public contracts and amber/red responses. Restored the original force of shallow nesting as a preference and the restriction on internal helper utilities. Removed earlier summary drift involving review urgency, shared boundaries, locale ownership and duplication harm. |
| Frontend | Checked all original sections: local placement and day-one exceptions, feature/scene boundaries, sibling public dependencies, public surfaces, sharing/state conditions, platform helpers, naming, locale/configuration, migration and review responses. Removed the added independent-testability requirement and approval qualifier. |

The reviewers found no further material changes in architectural meaning. This is independent agent review, not a mechanical proof or a human comprehension study. The source-integrity test protects the original comparison inputs; active wording may improve. The additions below were explicitly requested for the active frontend guidance and are kept separate from the historical comparison.

## Additional frontend guidance

On 29 November 2026, the repository owner requested these additions to the active frontend playbook:

- Separate presentational responsibilities from stateful or logical responsibilities.
- Let layout containers handle spatial composition while feature owners retain business logic.
- Keep UI copy in dictionaries and reference it from the view (JSX or the framework's equivalent UI syntax). Server-supplied text is the exception.
- Favour functional programming and composable functions.
- Treat three or more JSX nesting levels as a signal to reconsider composition.
- Colocate related stateful components. Multiple component functions can share a file when they belong together. One component per file is not inherently desirable.

These additions are recorded in the active skill and its placement and review references. They are local guidance, separate from the preserved historical comparison source.

## Language and source review across all eleven skills

The collection-wide review also inspected the other nine main skills. Descriptive headings expose purpose, project authority and selective detail. Each main file now offers a source route through its bundled reference, with primary links and explicit local adaptations. The router has its own small source reference; no skill requires the complete research map as default context.

The [framework map](../../standards/framework-evidence.md) traces every skill to the source-derived instruction or local requirement. The [walkthrough](skill-walkthrough.md) shows purposes, ordinary requests, expected artefacts and an invented connected example. The [README](../../README.md) exposes both routes along with the original research and source evaluation.

## Executed checks

- Shared baseline and canonical reference synchronisation: no drift after regeneration.
- Repository terminology registry and contextual lint: no findings across all skill Markdown.
- Configured Vale advisory rule: no findings across all skills, current canonical guidance and README.
- Portable Agent Skills validator: all eleven packages valid.
- Python suite with optional Vale enabled: 59 tests pass.
- Independent installation link checks: bundled reference targets resolve without repository siblings.

These checks establish structure, selected vocabulary consistency and the configured style signals. They do not establish framework certification, native client activation or universal readability. Current whitespace word counts are in [context-budget.json](context-budget.json); the previous split trial remains separately labelled historical evidence.
