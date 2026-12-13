---
name: rust-rules
description: The shared Rust rule library behind the Rust skills - 258 short rules with bad/good examples, one file per rule, adapted from leonardomso/rust-skills (MIT) to the house style. Use to look up a rule by its ID (such as own-borrow-over-clone or async-no-lock-await), to find which skill covers a Rust topic, or for a broad Rust review that spans many topics.
---

# Rust rule library

258 rules, one file each: `rules/<id>.md` in this skill's folder (normally
`~/.config/opencode/skills/rust-rules/rules/`). They come from
[leonardomso/rust-skills](https://github.com/leonardomso/rust-skills) (MIT, see `LICENSE`) and
have been adapted to the house skills.

## How the rules fit with the house skills

- Every rule is listed in exactly one skill, which says when it applies (table below). Start
  there; open a rule file only when its case comes up.
- When a rule and a house skill disagree, the house skill wins. Rules that needed it start with a
  **House note**: read it first.
- A rule describes a tool, not an obligation. Whether a pattern pays for itself in this code is
  decided by `rust-readability`.
- Examples are kept short: they often `unwrap()` or skip error context. Real code follows
  `rust-error-design`.
- Some rules need a recent toolchain (Rust 1.95+, 1.100+) or nightly. The skills' lists mark them.
  Check the repo's `rust-toolchain.toml` or `rust-version` first.
- In reviews and explanations, state the principle in plain words and name the skill. A rule ID
  goes in parentheses at most.

## Where each category lives

| Prefix | Topic | Skill |
|---|---|---|
| `own-` | Ownership & Borrowing | `rust-ownership` |
| `err-` | Error Handling | `rust-error-design` (5), `rust-library-api` (1) |
| `mem-` | Memory Optimization | `rust-performance` (18), `rust-ownership` (2) |
| `unsafe-` | Unsafe Code | `rust-unsafe` |
| `api-` | API Design | `rust-library-api` (13), `rust-idiomatic` (10) |
| `async-` | Async/Await | `rust-async` |
| `conc-` | Concurrency | `rust-async` |
| `opt-` | Compiler Optimization | `rust-performance` |
| `num-` | Numeric & Arithmetic Safety | `rust-idiomatic` |
| `type-` | Type Safety | `rust-idiomatic` (11), `rust-unsafe` (1), `rust-library-api` (1) |
| `trait-` | Trait & Generics Design | `rust-library-api` (5), `rust-idiomatic` (1) |
| `conv-` | Conversions | `rust-idiomatic` |
| `const-` | Const & Compile-Time | `rust-idiomatic` |
| `serde-` | Serde | `rust-serde` |
| `pat-` | Pattern Matching | `rust-readability` |
| `macro-` | Macros | `rust-macros` |
| `closure-` | Closures | `rust-ownership` |
| `coll-` | Collections | `rust-idiomatic` |
| `name-` | Naming Conventions | `rust-readability` (9), `rust-idiomatic` (4), `rust-library-api` (3) |
| `test-` | Testing | `rust-testing` (13), `rust-performance` (1), `rust-library-api` (1) |
| `doc-` | Documentation | `rust-library-api` (11), `rust-unsafe` (1), `rust-readability` (1) |
| `obs-` | Observability | `observability` |
| `perf-` | Performance Patterns | `rust-performance` |
| `proj-` | Project Structure | `rust-architecture` (7), `rust-library-api` (3), `supply-chain` (3) |
| `lint-` | Clippy & Linting | `rust-readability` (8), `rust-library-api` (2), `rust-unsafe` (1), `supply-chain` (1) |
| `anti-` | Anti-patterns | `rust-error-design` (1), `rust-readability` (1) |
