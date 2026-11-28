# Review signals and checklist

Read the relevant sections before deciding or changing this concern. These rules preserve the original architecture; the wording and organisation support navigation.

## Find the relevant rule

- [Amber / red flags](#amber--red-flags)
- [Review/refactor checklist](#reviewrefactor-checklist)

## Amber / red flags

Amber (watch):

* markup reaches three or more levels of nesting: reconsider meaningful component and layout boundaries,
* component files are fragmented despite cohesive stateful functions,
* a simple UI change touches multiple features,
* scenes start accumulating business rules,
* duplicate hooks appearing across features,
* imports begin reaching into feature internals,
* onboarding feedback says “hard to find where behaviour lives”.

Red (act now):

* deep imports across features become normal,
* a scene combines routes, rules, state and UI into one file,
* shared components start carrying feature workflow logic,
* presentation and feature logic are entangled, or layout containers acquire feature workflow responsibilities,
* static user-facing copy appears directly in markup rather than referenced dictionaries,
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
9. Verify the distinction between components, features and scenes before reviewing internal composition.
10. Check functional composition, separation of presentation from logic, dumb layout containers and referenced dictionaries (except direct server text).
11. Treat three or more levels of markup nesting as a decomposition signal; keep cohesive related stateful functions colocated when appropriate.
