---
name: rust-library-api
description: Designing the public API of a Rust library crate that other crates or teams depend on - a small public surface, flexible parameters (impl Into, AsRef, RangeBounds), sealed and extension traits, #[non_exhaustive], Send futures, re-exports and Cargo features, MSRV, typed error types for libraries, and rustdoc with examples and Errors/Panics sections. Use when creating or changing a shared crate's public API or documentation; code inside a single service follows rust-readability and rust-idiomatic instead.
---

# Library crate APIs

A shared crate's public API is a promise to every crate that depends on it. Breaking it costs
everyone downstream a change; adding to it is cheap. Service code is different: there you can
change a function and all its callers in one step.

## What applies where

| | Service code (one binary) | Shared library crate |
|---|---|---|
| Errors | `anyhow` + context; typed only where a caller branches (`rust-error-design`) | Typed errors in the public API (`err-thiserror-lib`) |
| Docs | One line per public item (`rust-readability`) | Full rustdoc: summary, examples, `# Errors`, `# Panics` |
| Flexible parameters (`impl Into<T>`, generics) | Concrete types until a second use exists | Where they make the API easier to call |
| Future-proofing (`#[non_exhaustive]`, sealed traits) | Not needed: change the code when you need to | Decide deliberately for every public type |

## Before changing a public API

- Does anything need to be public? Keep items `pub(crate)` until a user outside needs them.
- Does a public signature expose a third-party type? Then that crate's version is part of your API.
- Would the change break a downstream crate? Then it's a new major version, or a different change.
- Are public types, and the futures your async functions return, `Send`? Assert it so it stays that way.
- Does every public item have a useful first line in `cargo doc`?

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

**Error Handling**

- `err-thiserror-lib` - Use `thiserror` for library error types

**API Design**

- `api-sealed-trait` - Use sealed traits to prevent external implementations while allowing use
- `api-extension-trait` - Use extension traits to add methods to external types
- `api-impl-into` - Accept `impl Into<T>` for flexible APIs, implement `From<T>` for conversions
- `api-impl-asref` - Use `AsRef<T>` when you only need to borrow the inner data
- `api-non-exhaustive` - Use `#[non_exhaustive]` on public enums and structs for forward compatibility
- `api-serde-optional` - Make serde a feature flag, not a hard dependency for library crates
- `api-impl-fromiterator` - Implement `FromIterator` and `Extend` for collection types, and `IntoIterator` for all three reference forms
- `api-operator-overload` - Overload operators only when the semantics are natural and unsurprising
- `api-dont-leak-types` - Prefer `std` types in public APIs; expose third-party types only when they give a clear benefit
- `api-impl-rangebounds` - Accept `impl RangeBounds<T>` for range parameters instead of separate bounds or a concrete `Range`
- `api-no-glob-reexports` - Re-export items one by one, not with `pub use module::*`
- `api-sans-io` - Take `impl Read`/`impl Write` (or their async counterparts) instead of files or paths for one-shot I/O
- `api-types-send` - Make public types and the futures they produce `Send`, and assert it so it stays that way

**Type Safety**

- `type-numeric-fmt` - Implement `LowerHex`, `UpperHex`, `Octal`, and `Binary` for numeric newtypes

**Trait & Generics Design**

- `trait-associated-type-vs-generic` - Use an associated type when each impl has exactly one output type; use a generic parameter when a type can implement the trait for many input types
- `trait-blanket-impl` - Use a blanket impl `impl<T: Bound> Trait for T` to give behaviour to every type that satisfies a bound
- `trait-coherence-newtype` - Respect the orphan rule; wrap a foreign type in a newtype to implement a foreign trait on it
- `trait-default-methods` - Define a trait in terms of a few required methods plus defaulted ones built on top of them
- `trait-object-safety` - Keep a trait dyn-compatible (object-safe) when you need `dyn Trait`

**Naming Conventions**

- `name-iter-method` - Name iterator methods `iter()`, `iter_mut()`, and `into_iter()`, and implement `IntoIterator` for owned, `&`, and `&mut`
- `name-iter-type-match` - Name iterator types after their source method
- `name-crate-no-rs` - Name crates for what they do, without a `-rs` or `-rust` suffix

**Testing**

- `test-doctest-examples` - Keep documentation examples as executable doctests

**Documentation**

- `doc-all-public` - Document all public items with `///` doc comments
- `doc-module-inner` - Use `//!` for module-level documentation
- `doc-examples-section` - Include `# Examples` with runnable code
- `doc-errors-section` - Give every fallible public function an `# Errors` section that lists each failure condition and links the error variants
- `doc-panics-section` - Include `# Panics` section for functions that can panic
- `doc-question-mark` - Use `?` in examples, not `.unwrap()`
- `doc-hidden-setup` - Use `# ` prefix to hide example setup code
- `doc-intra-links` - Link types, methods, and modules in doc comments with intra-doc links such as [`Type`] and [`Self::method`]
- `doc-cargo-metadata` - Fill `Cargo.toml` metadata for published crates
- `doc-crate-readme` - Unify the README and crate root docs with `#![doc = include_str!("../README.md")]`
- `doc-alias-suggestions` - Add `#[doc(alias = "...")]` so users and rustc find an item under the name they expect

**Project Structure**

- `proj-pub-use-reexport` - Use pub use for clean public API
- `proj-feature-additive` - Design Cargo features to be strictly additive
- `proj-msrv-declare` - Declare `rust-version` (MSRV) in Cargo.toml and test it in CI

**Clippy & Linting**

- `lint-missing-docs` - Warn on missing documentation for public items
- `lint-cargo-metadata` - Enable clippy::cargo for published crates
<!-- rule-files:end -->
