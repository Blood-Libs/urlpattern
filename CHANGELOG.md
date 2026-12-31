# Changelog

All notable changes to `urlpattern` (`Blood-Libs/urlpattern`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Public Types & Options (`types.blood`):** `Error`, `TokenKind`, `UrlPatternOptions` (`default`, `case_insensitive`), `UrlPatternInit` (builder API for all 8 components + `base_url`), `ParsedUrl`, `UrlSpans`, `MatchInput`, `UrlPatternComponentResult` (`group`, `has_group`, `group_count`), `UrlPatternResult`, `CaptureSpan`, `PartKind`, `PartModifier`, `Part`, and `ComponentOptions`.
- **Unicode Identifier Tables (`unicode_id.blood`):** Compact binary-searched Unicode `ID_Start` and `ID_Continue` tables (`is_valid_name_codepoint`) with an inline ASCII fast path for full WHATWG group-name conformance.
- **Self-Contained WHATWG URL Parser & Canonicalizer (`url_canon.blood`):** `ParsedUrl.parse`, `ParsedUrl.parse_with_base`, RFC 3492 Punycode/IDNA hostname encoding, RFC 5952 IPv6 canonicalization, IPv4 normalization, dot-segment resolution, all 10 WHATWG component canonicalization callbacks, and the zero-allocation `try_split_canonical_url` ASCII fast splitter.
- **WHATWG Tokenizer, Constructor String Parser & Part Compiler (`tokenizer.blood`, `constructor_parser.blood`, `parser.blood`):** Full 11-state constructor string splitter, strict/lenient tokenizer, part compiler with `:name`, `*`, `(regex)`, `?`/`*`/`+` modifiers, `{prefix:name(re)suffix}` groups, duplicate name rejection, and canonical `generate_pattern_string` / `generate_regexp_and_names`.
- **Four-Tier Structured Matcher & Linear-Time NFA Engine (`matcher.blood`, `regex_engine.blood`, `urlpattern.blood`):**
  - Tier 0 (`Literal`), Tier 1 (`SingleCapture`), Tier 2 (`SegmentChain` zero-allocation multi-segment bytecode for `:param`, `:param?`, `:id(\d+)`, `:ext(a|b|c)`, `*`, and `*.:ext(a|b)`), and Tier 3 (`FullNfa` linear-time Thompson NFA + PikeVM supporting `[...]` set ops `--`/`&&`/`~~`, quantifiers, lazy modifiers, inline flags, and `ignore_case`).
  - Zero-allocation `test_url` / `test_parsed` and 0-alloc-on-miss `exec_url` / `exec_parsed`.
- **Verification Suite (37 suites, 0 failed, 0 lint findings):**
  - `wpt_tests.blood`: all **351 active WPT `urlpatterntestdata.json`** conformance cases from `urlpattern 0.6.0`.
  - `urlpattern_tests.blood`: all upstream regression issues (`#26`, `#46`, `#54`, `#61`, `#72`, `#78`, fuzz), all 4 tiers, `ignore_case`, default port elision, IPv4/IPv6, relative URLs, and ReDoS linear-time tests.
  - `budget_property_tests.blood`: 3 `@budget(max_heap_allocs: 0)` proofs + 4 `std.Tape` property/fuzz suites verifying fast-tier vs reference-NFA equivalence, `test == exec.is_some()`, canonical splitter vs full parser equivalence, and zero traps on arbitrary inputs.
