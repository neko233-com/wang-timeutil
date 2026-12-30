---
name: wang-timeutil
description: "Parse and format durations and civil dates deterministically."
---

<!-- wang-library-agent-skill:v1 -->
# wang-timeutil

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-timeutil`, manifest version `0.2.0`, entry `src/TimeUtil.wang`.
- Source revision: `ff1fac5728de6f7057dd71c28f2f0431ad23773a` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/TimeUtil.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `TimeUtil = { git = "https://github.com/neko233-com/wang-timeutil", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import TimeUtil;`. Do not silently update an existing lock.

## Choose the API

`ParseDuration`, `FormatDuration`, `IsValidDate`, `DaysFromCivil`, `CivilFromDays`, `Weekday`

- Use strict date validation and test leap-year boundaries/civil roundtrips. Keep caller time zone separate from civil conversion.

## Boundaries

- Not timezone database, wall-clock scheduler or DST resolver.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Timeutil.test.wang`.
- Example from repo root: `wang test tests/Timeutil.test.wang --strict -j 1` and `wang test tests/Timeutil.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

0.2 canonical `TimeUtil`: checked nonnegative duration parsing (max256 characters, int64 milliseconds; -1 invalid/overflow); signed formatting supports INT64_MIN, negative strings are intentionally not parseable by ParseDuration. Gregorian date APIs accept years 0001–9999, no timezone/locale. Invalid DaysFromCivil returns INT64_MIN, CivilFromDays/ParseDate year0, Weekday -1, FormatDate empty. Use reviewed exact main lock. Stock Mac CWANG=0 f8303 check and six primary tests; no new native proof.
