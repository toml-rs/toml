# Design principles

## TOML compliance

- Support the latest released version of the TOML specification
- Pass TOML compliance suite for the support specification version

## Cargo is the priority use case

Cargo's use cases:
- Parse a TOML document, key, or value
  - Option to preserve spans for semantic diagnostics, independent of the lifetime of the input or parser
  - Provide a `Value` type for capturing unknown content
  - Support `serde`
- Parse a TOML key-value pair, ensuring there are no standard tables, inline tables, or comments are used
- Generate a TOML document, key, or value
  - Where possible without losing information, generate output compatible with TOML 0.5 and later to avoid raising the MSRV
- Edit TOML documents while preserving formatting

Runtime performance priority: a successful TOML document parse when the caller does not need spans

Behavior:
- Consistent behavior across document and format-preserving parsers, including error messages
- Errors provide sufficient information for callers to generate rustc-like error messages
- Parsing behavior must maintain syntactic compatibility, blocking support for unreleased TOML spec versions

## Human-maintainable

- Ensure consistent parse behavior
  - Verify consistency through the test suite
  - Share as much implementation as practical across the parsers and generators
- Clear connection between the parser and official grammar
- Clear how to update the parser when the grammar changes

## Ecosystem

- Provide a `serde_json`-like API
- Minimize build times
  - When other goals conflict, allow callers to opt-in to longer build times through feature flags
- Safe against malicious input
- Use #![forbid(unsafe_code)] by default, allowing justified uses of unsafe behind feature flags
- `no_std` support for parsing and generating a TOML document
- Allow callers to work with arbitrary-precision integers, even if they must provide their own higher-level integration (e.g., `serde`)
- Minimize the frequency of breaking releases for crates with types expected to appear in callers' APIs (`toml_datetime`, `serde_spanned`, and `toml` for `toml::Value`)
- Provide a minimal built-in error renderer for prototyping
  - Assume applications with more sophisticated diagnostic needs will use their own renderer, like `annotate-snippets`
