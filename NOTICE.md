# NOTICE

`urlpattern` (`Blood-Libs/urlpattern`) is an independent, clean-room pure Blood
implementation of the WHATWG URLPattern Living Standard.

## Upstream Reference & Specification Studied

- **WHATWG Standard:** [URLPattern Living Standard](https://urlpattern.spec.whatwg.org/)
  and [URL Living Standard](https://url.spec.whatwg.org/).
- **Rust Reference Crate:** `denoland/rust-urlpattern` (`urlpattern` `0.6.0`, 61.3M+ downloads on crates.io)
  - **Repository:** <https://github.com/denoland/rust-urlpattern>
  - **Crates.io `urlpattern 0.6.0` VCS SHA (`.cargo_vcs_info.json`):** `e29804d15bdc60797c1c7f715d90480ace0bb451`
  - **Original Authors / Copyright:** Copyright (c) 2021 the Deno authors; `crowlKats <crowlkats@toaxl.com>`
  - **Original License:** MIT License (`MIT`)
- **Test Vector Heritage:** Web Platform Tests (WPT) `urlpatterntestdata.json`
  (all 351 active cases from `urlpattern 0.6.0`) and upstream issue regressions
  (`issue26`, `issue46`, `issue54`, `issue61`, `issue72`, `issue78`,
  `matcher_matches_doesnt_crash`).
- **Foundational Algorithms:**
  - RFC 3492 Punycode Bootstring encoding for internationalized hostnames.
  - RFC 5952 canonical IPv6 compression.
  - Russ Cox's linear-time Thompson NFA & PikeVM simulation
    (<https://swtch.com/~rsc/regexp/regexp2.html>) for backtracking-safe custom
    `(regexp)` group compilation and matching.

## Architecture Implemented

- **Tokenizer & Pattern Compiler (`tokenizer.blood`, `parser.blood`, `unicode_id.blood`):**
  WHATWG strict/lenient tokenizer with full Unicode `ID_Start`/`ID_Continue`
  group-name tables, part parser (`FixedText`, `SegmentWildcard`, `FullWildcard`,
  `Regexp` with `?`/`*`/`+` modifiers and `{prefix:name(re)suffix}` groups),
  duplicate group name rejection, and canonical pattern-string serializer.
- **Constructor String Parser & URL Canonicalizer (`constructor_parser.blood`, `url_canon.blood`):**
  11-state WHATWG constructor string splitter with `{...}`/`(...)`/`[...]` nesting
  awareness, self-contained WHATWG URL parser, Punycode/IDNA, IPv4/IPv6
  canonicalization, percent-encode sets, default port elision, base URL
  inheritance, and a zero-allocation canonical ASCII URL splitter.
- **Four-Tier Structured Matcher & Linear-Time NFA Engine (`matcher.blood`, `regex_engine.blood`, `urlpattern.blood`):**
  Tier 0 (`Literal`), Tier 1 (`SingleCapture`), Tier 2 (`SegmentChain` for
  multi-segment `:param`, `:param?`, `:id(\d+)`, `:ext(a|b|c)`, `*`, and
  `*.:ext(a|b)` routes with 0 heap allocations), and Tier 3 (`FullNfa`
  Thompson/PikeVM supporting `[...]` set ops `--`/`&&`/`~~`, quantifiers,
  lazy modifiers, inline flags, and `ignore_case`).

This repository contains no source code copied verbatim from any upstream Rust
crate; all Blood source files are original implementations written in Blood
`v0.0.26` and licensed under the MIT License (see `LICENSE`).
