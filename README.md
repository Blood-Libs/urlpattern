# `urlpattern` — Pure Blood WHATWG URLPattern Parser, Compiler & Matcher

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/urlpattern/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/urlpattern/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/urlpattern@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/urlpattern/](https://blood-libs.github.io/urlpattern/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.597 ms | 7.448 ms | **Blood 12.47× faster** |
| WASM32 `Oz` gz | 56.1 KiB | 384.7 KiB | -85% |
| Native ELF / RSS | 333.8 KiB / 2200 KiB | 2057.4 KiB / 8016 KiB | -84% ELF |
| LLVM Tests | 37/37 passed (1.45s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-dependency implementation of the **WHATWG URLPattern API** in pure
**Blood `v0.0.26`** with full semantic parity against Deno's
[`denoland/rust-urlpattern`](https://github.com/denoland/rust-urlpattern)
(`urlpattern 0.6.0`, 61.3M+ downloads on crates.io, `MIT`).

## Capabilities & Scope

- **Complete WHATWG URLPattern Standard (`urlpattern.blood`, `constructor_parser.blood`, `parser.blood`, `tokenizer.blood`):**
  - Shorthand constructor string parser (`UrlPattern.parse`, `UrlPattern.parse_with_base`,
    `UrlPattern.parse_with_options`) handling all 8 URL components (`protocol`, `username`,
    `password`, `hostname`, `port`, `pathname`, `search`, `hash`), base URL inheritance,
    default port elision (`http:80`, `https:443`, `ws:80`, `wss:443`, `ftp:21`), pathname
    joining, `\` escaping, `{...}` group nesting, `(...)` regex nesting, and IPv6 `[...]`
    bracket depth tracking.
  - Structured `UrlPatternInit` dictionary builder (`UrlPattern.from_init`,
    `UrlPattern.from_init_with_options`) and `UrlPatternOptions` (`ignore_case: bool`,
    applied to `pathname`, `search`, and `hash` per WHATWG spec).
  - Full part tokenizer & compiler: `FixedText`, `SegmentWildcard` (`:name`),
    `FullWildcard` (`*`), `Regexp` (`(pattern)`), modifiers (`?`, `*`, `+`),
    `{prefix:name(re)suffix}` explicit groups, full Unicode `ID_Start`/`ID_Continue`
    group-name validation, duplicate group-name rejection, canonical pattern string
    getters (`protocol()`, ..., `hash()`), and `has_regexp_groups()`.
- **Self-Contained WHATWG URL Parser & Canonicalizer (`url_canon.blood`):**
  - Zero external dependencies: includes a WHATWG URL parser (`ParsedUrl.parse`,
    `ParsedUrl.parse_with_base`), RFC 3492 Punycode/IDNA hostname encoding, RFC 5952
    IPv6 compression, IPv4 normalization, dot-segment resolution, opaque vs non-opaque
    pathname canonicalization, and exact WHATWG percent-encode sets.
  - Zero-allocation `try_split_canonical_url` fast path splits already-canonical ASCII
    HTTP/HTTPS/WS/WSS/FTP URLs into stack byte spans with **0 heap allocations**.
- **Four-Tier Structured Matcher + Backtracking-Safe Linear-Time NFA (`matcher.blood`, `regex_engine.blood`):**
  - **Tier 0 (`Literal`):** exact byte compare (or ASCII case-insensitive).
  - **Tier 1 (`SingleCapture`):** literal prefix/suffix + SIMD-backed `std.bytes.find_byte`
    delimiter check.
  - **Tier 2 (`SegmentChain`):** zero-allocation deterministic bytecode compiling standard
    multi-segment routes (`/api/:v/orgs/:org/repos/:repo/:tab?`, `/orders/:id(\d+)/items/:item`,
    `/assets/*.:ext(js|css|png|svg)`, wildcard subdomains) directly without regex NFA
    compilation!
  - **Tier 3 (`FullNfa`):** built-in linear-time Thompson NFA & PikeVM engine (immune to
    catastrophic ReDoS backtracking) supporting literals, `.`, `^`/`$`, `\b`/`\B`,
    `\d`/`\D`/`\w`/`\W`/`\s`/`\S`, `\xHH`/`\uHHHH`/`\u{...}`, character classes with
    nested set operations (`--` difference, `&&` intersection, `~~` symmetric difference),
    non-capturing groups `(?:...)`, inline flags `(?i:...)`/`(?-i:...)`, alternation `|`,
    and greedy/lazy quantifiers (`*`, `+`, `?`, `{n,m}` + `?`).
  - **`test_url` / `test_parsed` / `test_init` / `test`** → `bool` (zero-allocation fast
    path proven under `@budget(max_heap_allocs: 0)` across all 4 tiers!).
  - **`exec_url` / `exec_parsed` / `exec_init` / `exec`** → `Option<UrlPatternResult>`
    with exact per-component `input` and `groups` (`Option<str>`, with unmatched optional
    groups mapped to `.None`), performing **0 heap allocations on non-matches**.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles directly to native x86_64/arm64 and freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Proven zero-allocation hot paths:** 3 `@budget(max_heap_allocs: 0)` proofs verify zero
  heap allocations across `test_url` (all 4 tiers), `test_parsed`, non-matching
  `exec_url`/`exec_parsed`, and `ComponentMatcher.exec_bytes_into`.
- **Exhaustively verified:** 37 test suites covering **all 351 active WPT conformance
  cases** from `urlpattern 0.6.0`, all upstream issue regressions, ReDoS linear-time
  verification, and 4 `std.Tape` property/fuzz suites mathematically cross-checking
  Tier 0/1/2 fast matchers against the Tier 3 reference NFA and `try_split_canonical_url`
  against `ParsedUrl.parse`.

## Installation

Add `urlpattern` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "urlpattern", git: "https://github.com/Blood-Libs/urlpattern", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Shorthand Patterns, Named Groups & Custom `(regex)` Constraints

```blood
let route: urlpattern.UrlPattern = urlpattern.UrlPattern.parse(
    "https://*.example.com:8080/api/:version/users/:id(\\d+)/*\\?page=:page#section-*"
)?

assert route.has_regexp_groups()
assert route.hostname() == "*.example.com"
assert route.pathname() == "/api/:version/users/:id(\\d+)/*"

let url: str = "https://cdn.example.com:8080/api/v2/users/42/profile?page=3#section-bio"
assert route.test_url(url)

if route.exec_url(url) is .Some(res) {
    assert res.hostname.group("0") == .Some("cdn")
    assert res.pathname.group("version") == .Some("v2")
    assert res.pathname.group("id") == .Some("42")
    assert res.pathname.group("0") == .Some("profile")
    assert res.search.group("page") == .Some("3")
    assert res.hash.group("0") == .Some("bio")
}
```

### Optional Segments, `UrlPatternInit`, Base URLs & Case-Insensitive Matching

```blood
// Optional trailing segment
let repo: urlpattern.UrlPattern = urlpattern.UrlPattern.parse(
    "https://github.com/:org/:repo/:tab?"
)?
if repo.exec_url("https://github.com/Blood-Libs/urlpattern") is .Some(r) {
    assert r.pathname.group("org") == .Some("blood-libs")
    assert r.pathname.group("repo") == .Some("urlpattern")
    assert r.pathname.has_group("tab")
    assert r.pathname.group("tab").is_none()
}

// Structured init + case-insensitive matching
let init: urlpattern.UrlPatternInit = urlpattern.UrlPatternInit.empty()
    .with_pathname("/assets/*.:ext(js|css|png|svg)")
    .with_base_url("https://cdn.example.com")
let assets: urlpattern.UrlPattern = urlpattern.UrlPattern.from_init_with_options(
    init,
    urlpattern.UrlPatternOptions.case_insensitive(),
)?
assert assets.test_url("https://cdn.example.com/ASSETS/app.min.JS")
```

### Zero-Allocation Router Dispatch (`ParsedUrl`)

```blood
let req: urlpattern.ParsedUrl = urlpattern.ParsedUrl.parse(
    "https://api.example.com/api/v2/orgs/acme/repos/core/pulls"
)?
// Match one parsed request against any number of compiled routes with 0 heap allocations:
assert route.test_parsed(req) == false
```

## Parity & Coverage vs Upstream `urlpattern 0.6.0`

| Capability | Upstream `urlpattern 0.6.0` | `urlpattern` `v0.1.0` |
|---|---|---|
| Constructor string parser (11 states, `{...}`/`(...)`/`[...]` nesting) | Yes | Yes (100% parity) |
| `UrlPatternInit` + `base_url` inheritance & default port elision | Yes | Yes (100% parity) |
| `UrlPatternOptions { ignore_case }` | Partial (`Literal`/`SingleCapture` only in Rust `regex` backend) | Full across all 4 tiers (`Literal`, `SingleCapture`, `SegmentChain`, `FullNfa`) |
| Tokenizer & Part Compiler (`:name`, `*`, `(regex)`, `?`/`*`/`+`, `{...}`) | Yes (`icu_properties`) | Yes (built-in Unicode `ID_Start`/`ID_Continue` tables, 0 deps) |
| URL canonicalization (Punycode/IDNA, IPv4, IPv6, percent-encode sets) | Yes (`url` crate) | Yes (self-contained, 0 deps) |
| Structured fast-path matching without regex compilation | `Literal` + 1-capture `SingleCapture` only | 4-tier: `Literal`, `SingleCapture`, multi-segment `SegmentChain`, `FullNfa` |
| Custom `(regexp)` groups (incl. `--`, `&&`, `~~` set ops, lazy quantifiers) | Yes (`regex` crate) | Yes (built-in linear-time Thompson NFA & PikeVM, 0 deps) |
| Zero-allocation `test_url` / `test_parsed` | No (allocates `Url` / `MatchInput` / `Vec`) | Yes (`@budget(max_heap_allocs: 0)` proven across all 4 tiers) |
| WPT `urlpatterntestdata.json` conformance suite | 351 / 352 active (1 skipped ECMAScript-only) | **351 / 351 active passing** (100% parity) |
| Upstream issue regressions (`#26`, `#46`, `#54`, `#61`, `#72`, `#78`, fuzz) | 7 / 7 | 7 / 7 passing |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes | Yes (`caps: []`, `0 unsafe`, `0` external deps) |

## Notes & Scope Limits

- **ECMAScript lookaround & backreferences:** Consistent with `urlpattern 0.6.0`'s
  `regex::Regex` backend, linear-time Thompson/PikeVM matching intentionally rejects
  lookaround (`(?=...)`/`(?!...)`) and backreferences (`\1`) to preserve O(N × S)
  worst-case time and guarantee immunity against catastrophic ReDoS backtracking.
- **IDNA normalization:** Hostname canonicalization implements ASCII case folding,
  IDNA label separators (`.`, `U+3002`, `U+FF0E`, `U+FF61`), forbidden host/domain code
  point checks, and full RFC 3492 Punycode encoding (`xn--...`) without embedding the
  full UTS #46 mapping table.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `urlpattern` 0.6.0 + `url` 2.5.9 using identical fixtures, identical FNV-1a 64-bit output checksums (`14429935276313047832`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 310-urlpattern Benchmark Workload (WHATWG URLPattern Compilation, `test()` Routing Matrix & `exec()` Group Extraction)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.597 ms/call | 7.448 ms/call | **Blood 12.47× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2200 KiB | 8016 KiB | -73% |
| **Native ELF binary** (stripped release) | 333.8 KiB | 2057.4 KiB | -84% |
| **Release build time** (cold) | 3.0s | 14.3s | 4.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.392 ms/call | 9.151 ms/call | **Blood 6.57× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 205.5 KiB / **72.5 KiB** | 1384.4 KiB / 448.9 KiB | -84% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 133.4 KiB / **56.1 KiB** | 1049.5 KiB / 384.7 KiB | -85% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=37 executed=37 passed=37 failed=0 skipped=0 refused=0` (1.45s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 12.47× faster natively** (`0.597 ms` vs `7.448 ms`) and **Blood is 6.57× faster in WASM32** (-85% `Oz` gz), with `0 unsafe`, `caps: []`, -84% native ELF, and -73% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification references are documented in [`NOTICE.md`](NOTICE.md).
