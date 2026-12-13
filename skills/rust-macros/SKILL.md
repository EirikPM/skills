---
name: rust-macros
description: Writing Rust macros - deciding whether a macro is justified, macro_rules! hygiene with $crate paths and precise fragment specifiers, exporting declarative macros, cfg_select!, procedural macros in their own crate with syn and quote, spanned compile errors instead of panics. Use when writing, changing or reviewing a macro, after checking that a function or generic can't do the job.
---

# Macros

A macro is the last tool to reach for. Readers can't see what it expands to, editors help less,
and compile errors get worse (`rust-readability`: a macro only when a function can't do it).
Good reasons are few: impls that differ only in a type, a check at compile time, a small DSL that
no function signature can express.

Before writing one, show the developer the function or generic version and why it falls short.

- `macro_rules!` covers most cases. Use a procedural macro only when you need to parse Rust syntax.
- Refer to your own items as `$crate::…`, and use the narrowest fragment specifier (`expr`,
  `ident`, `ty`) rather than `tt`.
- Procedural macros live in their own `proc-macro = true` crate and report problems as spanned
  compile errors, never by panicking.
- `cfg_select!` (Rust 1.95+) replaces stacked `#[cfg]` blocks and the `cfg-if` crate.

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

- `macro-prefer-functions` - Reach for a macro only when a function or generic cannot express it
- `macro-rules-hygiene` - Rely on `macro_rules!` hygiene and use `$crate` for paths to your crate's items
- `macro-fragment-specifiers` - Capture with precise fragment specifiers, not raw `:tt`, where you can
- `macro-export-crate-path` - Export declarative macros with `#[macro_export]` and a clean import path
- `macro-private-helpers` - Hide macro-generated helper items behind a `#[doc(hidden)] pub mod __private`
- `macro-proc-two-crate` - Put procedural macros in a dedicated `proc-macro = true` crate and re-export from the facade
- `macro-proc-syn-quote` - Build procedural macros with `syn`, `quote`, and `proc-macro2`
- `macro-proc-error-spans` - Report proc-macro errors as spanned compile errors, never by panicking
- `macro-cfg-select` - Use `cfg_select!` (stable since Rust 1.95) to pick one compile-time branch instead of stacked `#[cfg]` or the `cfg-if` crate (Rust 1.95+)
- `macro-pin-impl-crate` - Pin a companion proc-macro crate to your crate's exact version with `=x.y.z`
<!-- rule-files:end -->
