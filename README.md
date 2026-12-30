# wang-timeutil

English | [简体中文](README-CN.md)

Duration parse/format, civil date conversion/weekday/strict ISO date parse, leap-year and days-in-month helpers.

0.2 canonical `TimeUtil`: checked nonnegative duration parsing (max256 characters, int64 milliseconds; -1 invalid/overflow); signed formatting supports INT64_MIN, negative strings are intentionally not parseable by ParseDuration. Gregorian date APIs accept years 0001–9999, no timezone/locale. Invalid DaysFromCivil returns INT64_MIN, CivilFromDays/ParseDate year0, Weekday -1, FormatDate empty. Use reviewed exact main lock. Stock Mac CWANG=0 f8303 check and six primary tests; no new native proof.
