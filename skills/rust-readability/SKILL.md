---
name: rust-readability
description: Make Rust easier for a teammate to follow through clear names, coherent control flow, cohesive operations and proportionate abstractions. Use when writing or reviewing Rust, or refactoring code that requires unnecessary jumps between functions and files.
---

# Readable Rust

Code is read far more often than it is written — mostly by teammates who didn't write it. Write
for the reader who opens the file cold: the name and the first few lines of a function should say
what it does, and the logic should read top to bottom without jumping around.

Improve the reader's understanding while preserving behavior, public contracts, security and the
project's supported Rust version. Treat style guidance as defaults, not reasons to rewrite
unrelated code or change those constraints.

## Reading flow

**Expose the main operation before its details.** A useful default is:

- In a module: imports, then its main types and entry points, with private helpers nearby.
- In an `impl`: constructors, then the main operations, then small accessors, private helpers last.
- Keep cohesive methods together. Follow a clear existing order; do not move shared helpers or
  unrelated items just to satisfy a universal caller-before-callee rule.

```rust
/// Handles one incoming approval message: decode, decide, persist.
pub async fn håndter(melding: &[u8], repo: &GodkjenningRepository) -> anyhow::Result<()> {
    let kommando = dekod(melding)?;
    let eksisterende = repo.finn(kommando.orgnr()).await?;
    match avgjør(eksisterende.as_ref(), &kommando)? {
        Beslutning::SettInn(ny) => repo.sett_inn(&ny).await?,
        Beslutning::Oppdater { id, endring } => repo.oppdater(id, endring).await?,
        Beslutning::Ignorer(_) => {} // This decision requires no state change.
    }
    Ok(())
}

fn dekod(melding: &[u8]) -> Result<GodkjenningKommando, UgyldigMelding> { /* … */ }

fn avgjør(
    eksisterende: Option<&Godkjenning>,
    kommando: &GodkjenningKommando,
) -> Result<Beslutning, UgyldigGodkjenning> { /* … */ }
```

Match a decision enum exhaustively when its cases have different behavior. An `if let` is
appropriate only when ignoring the other cases is intentional; do not hide an update or a
future decision variant to shorten the happy path.

**Keep a coherent operation together.** Extract a helper when it names a real concept, hides
substantial detail, or shares logic with the same meaning. Keep a straightforward sequence
inline when a helper would merely make the reader jump elsewhere. Related methods may share
one type; see `rust-architecture` for feature boundaries and cohesive operations.

**Make the happy path easy to see.** Guard clauses often reduce nesting. Preserve the order and
meaning of checks; retain a `match` when comparing alternatives is clearer:

```rust
// Before: the actual work is three levels deep
fn godkjenn(søknad: &Søknad, i_dag: Dato) -> Result<Godkjenning, Avslag> {
    if søknad.er_komplett() {
        if let Some(periode) = søknad.periode() {
            if periode.inneholder(i_dag) {
                Ok(Godkjenning::ny(søknad.orgnr(), periode))
            } else {
                Err(Avslag::UtenforPeriode)
            }
        } else {
            Err(Avslag::ManglerPeriode)
        }
    } else {
        Err(Avslag::Ufullstendig)
    }
}

// After: guards first, then the one thing the function does
fn godkjenn(søknad: &Søknad, i_dag: Dato) -> Result<Godkjenning, Avslag> {
    if !søknad.er_komplett() {
        return Err(Avslag::Ufullstendig);
    }
    let Some(periode) = søknad.periode() else {
        return Err(Avslag::ManglerPeriode);
    };
    if !periode.inneholder(i_dag) {
        return Err(Avslag::UtenforPeriode);
    }
    Ok(Godkjenning::ny(søknad.orgnr(), periode))
}
```

- `?` to propagate, `let … else` to unpack-or-return, guard clauses for preconditions.
- If nesting hides the normal flow, consider early returns, a named concept or a `match`.
  Judge whether the result is easier to follow; nesting depth alone does not require extraction.

**Name the steps.** A well-named local can make the intent visible:

```rust
// Needs a comment to be understood
if søknader.iter().filter(|s| s.eier == orgnr && !s.trukket && s.frist >= i_dag).count() > 0 { … }

// Explains itself
let har_åpen_søknad = søknader.iter().any(|s| s.eier == orgnr && s.er_åpen(i_dag));
if har_åpen_søknad { … }
```

- Iterator chains are great for plain transformations (`map`, `filter`, `any`, `sum`, `collect`).
  Use a `for` loop when the body awaits, logs, returns early or updates several things.
- Keep a readable closure inline. Use a named helper or loop when that makes its purpose,
  effects or failure paths easier to understand, not when it crosses a line-count threshold.
- Use `Option`/`Result` combinators for clear transformations; prefer `match` or `if let` when
  branches deserve attention. Chain length alone does not decide readability.

## Names tell the story

- Functions say *what*, not *how*: `finn_åpne_søknader`, not `filter_list`.
- Booleans read as yes/no questions: `er_åpen`, `har_tilgang`, `is_empty`.
- Prefer full words unless an abbreviation is established technical vocabulary or defined in the
  project glossary, such as `id`, `url`, `db`, `tx` or `orgnr`.
- Don't put the type in the name (`søknad_vec`, `orgnr_str`).
- Use the glossary's name consistently for the same concept. Do not introduce `approval` as an
  internal synonym for `godkjenning`; preserve different concepts such as `vedtak` and
  `godkjenning` when the domain distinguishes them. Keep external field names at the boundary.
- Domain in Norwegian, technique in English; comments, docs, log and error messages in English
  (AGENTS.md).

## One way per problem

A codebase where every file solves the same problem differently is hard to read, even when each
file is fine on its own. Before writing:

1. Look at how this repo already does it — errors, logging, config, DB access, tests, module
   layout — and do it the same way.
2. If the existing way causes a concrete problem, explain it and propose a bounded improvement
   and any necessary migration (`incremental-delivery`). Consistency does not require an
   unrelated repository-wide rewrite.

Defaults when the repo has no established way yet:

| Problem | House way | Details |
|---|---|---|
| Errors in services | `?` with operation context at boundaries. Use a typed outcome when callers handle it differently | `rust-error-design` |
| Logging | A unit-of-work span with approved fields. Report each failure once with its safe diagnostic detail | `observability` |
| Configuration | One typed `Config`, built at startup | `configuration` |
| Database | `sqlx::query!` in repositories; rows → domain via `TryFrom` | `sqlx-postgres` |
| Concurrency | `JoinSet` + `CancellationToken` | `rust-async` |
| Tests | Unit tests in `mod tests` in the same file; adapter tests against real Postgres/NATS | `rust-testing` |
| Code placement | Business features first; related operations together, with boundaries inside each feature | `rust-architecture` |
| Module files | `foo.rs` + `foo/` — or `mod.rs` if that's what the repo uses; one style per repo | lints below |
| Imports | Three groups: `std`, external crates, `crate::`; no glob imports outside tests | lints below |

## Every construct pays for itself

Each new concept costs the reader something. Patterns are tools for specific problems, not a
checklist:

| Use … | when … | otherwise |
|---|---|---|
| a newtype | the value has a rule (`Organisasjonsnummer`), or two values of one primitive type are easy to mix up | a plain field |
| a builder | staged construction or many optional parts make calls clearer | `new(…)`, a fallible constructor, or a struct literal |
| a trait | it expresses a useful boundary or substitution contract; one adapter can suffice | a concrete type |
| generics | useful variation or a boundary contract needs static dispatch | the concrete type |
| a typed error | a caller does something different per case | `anyhow` with context |
| a custom `Debug` | the type holds a secret or personal content | `#[derive(Debug)]` |
| a helper function | it names a meaningful step, hides detail or shares genuinely common logic | keep the coherent operation inline |
| a macro | a function can't do it | a function |

The test: would a teammate understand this faster with the abstraction or without it?

## Idiomatic by default

Prefer familiar forms from the standard library, crate documentation and existing code. Use
Clippy to spot specific problems; passing a lint does not establish the best design. Explain
choices that materially affect readability, rather than narrating every syntax choice.

These examples are defaults, not mechanical substitutions. Preserve evaluation order, side
effects and errors, and check that the form is available on the project's MSRV.

| Instead of | Write |
|---|---|
| `match x { Some(v) => v, None => return Err(e) }` | `let Some(v) = x else { return Err(e) };` or `x.ok_or(e)?` |
| `match r { Ok(v) => v, Err(e) => return Err(e.into()) }` | `r?` |
| a `match` where ignoring other cases is intentional | `if let` / `if let … else` |
| `match k { A \| B => true, _ => false }` | `matches!(k, A \| B)` |
| `x.map(f).unwrap_or(false)` | `x.is_some_and(f)` |
| `iter().filter(p).count() > 0` | `iter().any(p)` |
| a loop that only pushes transformed items | `.map(…).collect()` |
| `contains_key` followed by `insert`/`get_mut` | `entry(k).or_insert_with(…)` |
| `fn f(s: &String)`, `fn f(v: &Vec<T>)` | `fn f(s: &str)`, `fn f(v: &[T])` |
| `impl Into<Y> for X` | `impl From<X> for Y` |
| `format!("{}", id)` | `format!("{id}")` |
| an unnecessary `.clone()` | simplify ownership when clearer; retain an intentional clone when justified (`rust-idiomatic`) |
| `#[allow(lint)]` | `#[expect(lint, reason = "…")]` |

**Use tools for the checks they can make.** Follow the repository's formatting and lint policy;
use default `rustfmt` in a new project. The following lints are candidates for a shared baseline,
not an instruction to change configuration during an unrelated edit. With `-D warnings` in CI,
introduce agreed lints gradually and fix or justify their findings:

```toml
[workspace.lints.rust]
unsafe_code = "forbid"
unused_must_use = "deny"

[workspace.lints.clippy]
manual_let_else = "warn"                 # match/if-let that should be let-else
single_match_else = "warn"               # one-arm match + else → if let … else
redundant_else = "warn"                  # no else after return
if_not_else = "warn"                     # positive condition first
items_after_statements = "warn"          # fn/use items before statements in a block
uninlined_format_args = "warn"           # format!("{id}")
wildcard_imports = "warn"                # no `use foo::*` (tests may `use super::*`)
fn_params_excessive_bools = "warn"
struct_excessive_bools = "warn"
allow_attributes = "warn"                # #[expect] instead of #[allow]
allow_attributes_without_reason = "warn"
unwrap_used = "warn"
dbg_macro = "warn"
print_stdout = "warn"
print_stderr = "warn"
# mod_module_files = "warn"              # if the repo uses foo.rs + foo/ (no mod.rs)
```

Each crate in the workspace needs `[lints] workspace = true`. A `clippy.toml` with
`allow-unwrap-in-tests = true` keeps `unwrap()` usable in tests.

## Comments

- Comments say *why* — a business rule, a workaround, a non-obvious constraint — never what the
  next line does.
- Each public item gets a one-line doc comment saying what it's for.
- When code implements a rule or a decision, point to it: `// Rule from ADR 007: …`.
- No commented-out code; git remembers it.

## Review checklist

- [ ] The name and first lines of each function tell what it does
- [ ] Normal flow and distinct outcomes are clear; decision cases are not accidentally ignored
- [ ] Related methods stay together; helpers remove conceptual detail rather than just lines
- [ ] The same problem solved the same way as elsewhere in the repo
- [ ] Every trait, generic, builder, newtype, custom `Debug` and helper justified today
- [ ] Idiomatic forms preserve behavior and MSRV; project lint checks pass
- [ ] Comments explain why; no commented-out code

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

**Pattern Matching**

- `pat-let-else` - Use `let ... else` for early-return pattern extraction
- `pat-matches-macro` - Use `matches!()` for boolean pattern tests
- `pat-if-let-chains` - Use `if let` chains to combine pattern bindings and conditions (2024 edition)
- `pat-exhaustive-enum` - Match owned enums exhaustively; avoid catch-all `_` that hides new variants
- `pat-at-bindings` - Use `@` bindings to capture a value while matching it against a pattern

**Naming Conventions**

- `name-types-camel` - Use `UpperCamelCase` for types, traits, and enum names
- `name-variants-camel` - Use `UpperCamelCase` for enum variants
- `name-funcs-snake` - Use `snake_case` for functions, methods, variables, and modules
- `name-consts-screaming` - Use `SCREAMING_SNAKE_CASE` for constants and statics
- `name-lifetime-short` - Use short, conventional lifetime names: `'a`, `'b`, `'de`, `'src`
- `name-type-param-single` - Use single uppercase letters for type parameters: `T`, `E`, `K`, `V`
- `name-is-has-bool` - Use `is_`, `has_`, `can_`, `should_` prefixes for boolean-returning methods
- `name-acronym-word` - Treat acronyms as words in identifiers: `HttpServer`, not `HTTPServer`
- `name-weasel-words` - Name types for what they do; replace `Service`, `Manager`, `Factory`, and similar empty words with a specific noun

**Documentation**

- `doc-first-sentence` - Make the first sentence of a doc comment a short, one-line summary of about 15 words or fewer

**Clippy & Linting**

- `lint-pedantic-selective` - Enable clippy::pedantic selectively
- `lint-rustfmt-check` - Run cargo fmt --check in CI
- `lint-workspace-lints` - Configure lints at workspace level for consistent enforcement
- `lint-cfg-check` - Enable `unexpected_cfgs` and declare known cfgs to catch feature-gate typos
- `lint-clippy-nursery-selected` - Enable high-value `clippy::nursery` lints selectively, not the whole group
- `lint-build-warnings` - Deny warnings in CI with `build.warnings` instead of `RUSTFLAGS=-Dwarnings`
- `lint-expect-over-allow` - Use `#[expect(lint, reason = "...")]` instead of `#[allow]` when overriding a lint for one item
- `lint-clippy-groups` - Keep clippy's default groups on — `correctness` at deny; `suspicious`, `style`, `complexity`, and `perf` at warn — set them once in `[lints.clippy]`, and fail CI on their warnings

**Anti-patterns**

- `anti-over-abstraction` - Start concrete; add generics or traits when a second real use case appears
<!-- rule-files:end -->
