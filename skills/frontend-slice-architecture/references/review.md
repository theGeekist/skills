# Review signals and checklist

Read the relevant sections before deciding or changing this concern. These rules preserve the original architecture; the wording and organisation support navigation.

## Find the relevant rule

- [Amber / red flags](#amber--red-flags)
- [Review/refactor checklist](#reviewrefactor-checklist)

## Amber / red flags

Amber (watch):

* a simple UI change touches multiple features,
* scenes start accumulating business rules,
* duplicate hooks appearing across features,
* imports begin reaching into feature internals,
* onboarding feedback says “hard to find where behaviour lives”.
* a layout container owns feature business logic;
* user-facing UI copy sits inline in JSX or the framework's equivalent UI syntax;
* stateful and presentational responsibilities are hard to distinguish;
* JSX is nested three or more levels deep, which is a prompt to inspect composition rather than an automatic defect;
* related stateful components are split across files without a useful ownership or navigation reason.

Red (act now):

* deep imports across features become normal,
* a scene combines routes, rules, state and UI into one file,
* shared components start carrying feature workflow logic,
* global hooks become a dumping ground,
* features exceed size thresholds and become large, tightly coupled units.

Standard responses:

* duplication -> promote once abstraction is obvious,
* oversized feature -> split into sibling features,
* oversized scene -> push rules/state back into features; keep scene thin,
* deep imports -> enforce public surfaces and refactor immediately.

## Review/refactor checklist

1. Start every new behaviour in a feature.
2. Verify each feature exports a clear `index.*` public API.
3. Remove deep imports and replace with public-surface imports.
4. Keep route/page composition in scenes only; keep scenes thin.
5. Promote shared hooks/components only when repetition is painful.
6. Split oversized features/scenes before they become team bottlenecks.
7. Keep shared components free of feature workflow rules.
8. Preserve package-readiness: stable imports, clean boundaries.
9. Review presentational and stateful responsibilities, layout ownership, UI copy location and functional composition.
10. Treat three or more JSX nesting levels as a composition review signal.
11. Keep related stateful components together where useful; allow several related component functions in one file.
