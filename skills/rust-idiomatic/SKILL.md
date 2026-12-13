---
name: rust-idiomatic
description: Idiomatic Rust design for refactoring - naming conventions, type safety, API shape, dependency injection, patterns and anti-patterns. Distilled from the Rust API Guidelines, the Rust Design Patterns book and Microsoft's Pragmatic Rust Guidelines. Use when designing or reviewing Rust types, traits, modules or APIs, or when weighing alternative implementations against each other.
---

# Idiomatic Rust design

Rule IDs cited below: `C-*` = [Rust API Guidelines checklist](https://rust-lang.github.io/api-guidelines/checklist.html),
`M-*` = [Microsoft Pragmatic Rust Guidelines](https://microsoft.github.io/rust-guidelines/).
Patterns/idioms/anti-patterns refer to the [Rust Design Patterns book](https://rust-unofficial.github.io/patterns/).
Many of these have a local rule file with examples (see Rule files at the end). When a rule's
exact wording matters, fetch the source page rather than guessing.

The IDs are **source pointers for you**, not vocabulary for the developer: when explaining or
citing guidance in conversation, state the principle in plain words and name the skill — keep
the IDs out of it (at most in parentheses).

Use these as design defaults in the context of the existing project. Preserve behavior, public
contracts and MSRV; do not introduce a new abstraction or newer syntax merely to match an idiom.

## Naming

- Casing per RFC 430: `snake_case` functions/fields, `UpperCamelCase` types/variants (C-CASE).
- No `get_` prefix on getters; `field()` and `field_mut()` (C-GETTER).
- Iterators: `iter()`, `iter_mut()`, `into_iter()` (C-ITER).
- Consistent word order across error variants and functions, e.g. verb-object-error (C-WORD-ORDER).

Use the team's Norwegian vocabulary for business operations such as `Søknad::trekk`. Keep the
standard Rust spelling for constructors, conversions, iterators and trait methods. A caller who
knows Rust should be able to infer what happens to a value from the method name and signature.

### Constructors on structs

Define the ordinary constructor as an associated function named `new` in the struct's own
`impl`. Use that spelling for Norwegian domain types too. Pass required inputs as parameters.
Return `Result<Self, E>` when construction must validate them. When a no-argument `new()`
creates a meaningful default, give `Default` the same behavior.

```rust
#[derive(Default)]
pub struct Søknadsutkast {
    merknad: String,
}

impl Søknadsutkast {
    pub fn new() -> Self {
        Self::default()
    }
}
```

### Naming a conversion

| Prefix | What the caller can infer | Example |
|---|---|---|
| `as_` | Borrows the receiver and exposes an existing view without allocation or conversion work. | `str::as_bytes` |
| `to_` | The original stays usable. Producing the result involves work such as checking an encoding, computing a value or copying owned data. The result may still borrow. | `Path::to_str` checks UTF-8 and returns `Option<&str>`. |
| `into_` | Takes ownership of a non-`Copy` receiver and yields an owned result. Cost depends on the operation. | `String::into_bytes` reuses its buffer. |

A by-value receiver can also be `Copy`. For example, `f64::to_radians(self)` computes a new
value and the caller can still use the original. [Rust API Guidelines (C-CONV)](https://rust-lang.github.io/api-guidelines/naming.html#ad-hoc-conversions-follow-as_-to_-into_-conventions-c-conv)

For a feature that needs both to inspect submitted text and to pass ownership to storage:

```rust
pub struct Søknadstekst(String);

impl Søknadstekst {
    pub fn as_str(&self) -> &str {
        self.0.as_str()
    }

    pub fn into_inner(self) -> String {
        self.0
    }
}
```

Select the operation the caller actually needs. Add a named conversion when the name explains
the choice. For a canonical infallible, lossless conversion, prefer `From`. Its fallible
counterpart is `TryFrom`. A named method can also return `Result`, for example
`BufWriter::into_inner` can fail while writing buffered bytes. Use `Display` when callers
need the ordinary textual representation.

## Types carry the invariants

- **Newtype over primitive** (C-NEWTYPE, M-STRONG-TYPES): `Organisasjonsnummer(String)` not `String`.
  Parse, don't validate: the fallible constructor is the *only* way in, so an instance is proof of
  validity (M-STRONG-TYPES-GUARD, C-VALIDATE):

  ```rust
  impl Organisasjonsnummer {
      pub fn parse(input: &str) -> Result<Self, UgyldigOrganisasjonsnummer> { /* ... */ }
  }
  ```

- Use a descriptive enum for a mode whose meaning is unclear at the call site, such as
  `Sortering::{Stigende, Synkende}` (C-CUSTOM-TYPE). A boolean predicate or genuinely optional
  value does not automatically need a wrapper type.
- Eagerly derive common traits where semantics allow: `Debug, Clone, PartialEq, Eq, Hash, Default`
  (C-COMMON-TRAITS, C-DEBUG). All public types implement `Debug` (M-PUBLIC-DEBUG) — for
  sensitive-data types, a hand-written redacting impl (see the `observability` skill).
- Keep struct fields private and construct the value through its constructor or builder
  (C-STRUCT-PRIVATE, C-CTOR).
- No trait bounds on struct definitions — bounds belong on the impls that need them (C-STRUCT-BOUNDS).
- Types used across an async runtime should be `Send + Sync` (C-SEND-SYNC); losing this is a
  common accidental regression when adding `Rc`/`RefCell`.

## Functions and API shape

- Clear receiver ⇒ method, not free function (C-METHOD). Core functionality lives as inherent
  methods, not only behind traits (M-ESSENTIAL-FN-INHERENT).
- Keep related methods on a cohesive type: `Konto::sett_inn` and `Konto::ta_ut` share balance
  rules. Application orchestration can likewise have several related operations. Do not create
  a new struct for each method; use functions when there is no meaningful receiver.
- Return values, never out-parameters (C-NO-OUT).
- Accept borrowed, general types: `&str` not `&String`, `&[T]` not `&Vec<T>` (idiom: borrowed types
  for arguments). Take `T` by value only when you need ownership (C-CALLER-CONTROL).
- Implementing `From` or `TryFrom` supplies the corresponding `Into` or `TryInto` implementation.
  Use `AsRef` when callers need a cheap, infallible reference conversion (C-CONV-TRAITS).
- Prefer `async fn` where suitable (M-ASYNC-FN). A trait may need an explicit
  `-> impl Future<Output = T> + Send` contract for spawning; dynamic dispatch may need a boxed
  future adapter. Keep the required bounds and follow the project's supported Rust version.
- Abstractions should not visibly nest (M-SIMPLE-ABSTRACTIONS); never expose `Arc<Mutex<T>>` in a
  signature (M-AVOID-WRAPPERS). Heavyweight services use the handle pattern (M-SERVICES-CLONE):

  ```rust
  #[derive(Clone)]
  pub struct GodkjenningRepository { inner: Arc<Inner> }   // Clone = cheap handle copy
  ```

## Dependency injection: the escalation ladder (M-DI-HIERARCHY)

Use the simplest mechanism that expresses the actual dependency:

- **Concrete type** when no substitution or dependency boundary is needed.
- **Enum dispatch** for a small, closed set of alternatives, such as a real and fixed clock.
- **A cohesive trait** when a feature needs a port, callers need substitution, or implementations
  share a useful contract. One adapter can justify a port that keeps driver details outside the
  feature's business logic. The contract may have several related methods.
- **Generic parameter** for static dispatch through that contract when signatures remain clear.
- **`dyn Trait`** for runtime choice or heterogeneous implementations when useful. Hide storage
  details behind a meaningful handle where that improves the public API, not by reflex.

For example, a persistence port can group the operations its feature needs. This interface
sketch uses explicit `Send` futures; its domain types belong to the feature:

```rust
use std::future::Future;

trait SøknadRepository {
    fn finn(&self, id: SøknadId)
        -> impl Future<Output = anyhow::Result<Option<Søknad>>> + Send;

    fn lagre(&self, søknad: &Søknad)
        -> impl Future<Output = anyhow::Result<()>> + Send;
}
```

Do not split this into `FinnSøknad` and `LagreSøknad` traits solely to make each trait have one
method. Split when callers need genuinely different capabilities. A trait for every helper or
dependency adds no value by itself.

When refactoring, moving *down* this ladder (removing unneeded abstraction) is as valuable as
moving up.

## Construction of complex values

- Builder when there are several optional parts (C-BUILDER, M-INIT-BUILDER).
- Setters are infallible; all validation is consolidated in `build() -> Result<T, E>` (M-BUILD-RESULT).

## State, resources, ownership

- RAII guards tie validity to scope (pattern: RAII guard; idiom: finalisation in destructors).
  Destructors never fail (C-DTOR-FAIL).
- `mem::take`/`mem::replace` to move a value out from behind `&mut self` — the idiomatic answer to
  "changing an enum variant in place" instead of cloning.
- Temporary mutability: build with `mut`, then rebind without it so later code cannot mutate.
- When borrows across fields are awkward, first narrow the borrow or make ownership explicit.
  Split the struct when it reveals real responsibilities; do not restructure solely to remove
  a cheap, intentional clone.

## Anti-patterns — flag these on sight

- **Unnecessary cloning**: consider narrower borrows, `mem::take` or moving ownership. Retain an
  intentional clone when it makes ownership clearer and its cost is acceptable; do not trade
  readability for speculative allocation savings.
- **Deref polymorphism**: implementing `Deref` to fake inheritance. Only smart pointers implement
  `Deref` (C-DEREF).
- **`#![deny(warnings)]`**: breaks builds on new toolchains. Configure lints in `Cargo.toml`
  `[lints]` instead; escalate in CI.
- **`#[allow(...)]`** to silence a lint: use `#[expect(lint, reason = "...")]` — it errors when the
  lint stops firing, so overrides can't rot (M-LINT-OVERRIDE-EXPECT).
- **Mutable/global statics** for state or config — breaks test isolation and composability
  (M-AVOID-STATICS). Pass state in.
- **Glob re-exports / preludes** in application code (M-NO-GLOB-REEXPORTS, M-NO-PRELUDE).

## When alternatives exist, surface them

Discuss alternatives when they materially affect architecture, public contracts or the reader's
understanding. Follow an established choice for routine local code; do not require a design
discussion for every helper or syntax choice (see `incremental-delivery` and the advisor workflow):

- enum dispatch vs trait object vs generic parameter (the DI ladder above)
- newtype vs type alias (alias adds no safety — C-NEWTYPE usually wins for domain values)
- one module split vs many small crates (M-SMALLER-CRATES, M-BALANCED-MODULES)
- `Clone` handle vs `&`-borrowing for services
- sync vs async for a boundary
- builder vs struct-literal-with-`Default` (`..Default::default()`)

## Quick review checklist

- [ ] Domain values behind validated newtypes; no stringly-typed parameters
- [ ] Conversion names communicate borrowing, work and ownership. Check the receiver as well as the result.
- [ ] Public types: `Debug` (+ redaction where sensitive), common traits derived
- [ ] Parameters communicate their meaning; ownership and shared state have a clear API
- [ ] Related operations stay cohesive; ports represent real boundaries or substitution needs
- [ ] Clones are intentional; no `Deref` inheritance; lint exceptions follow project policy

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

**API Design**

- `api-builder-pattern` - Use Builder pattern for complex construction
- `api-builder-must-use` - Mark builder methods with `#[must_use]` to prevent silent drops
- `api-newtype-safety` - Use newtypes to prevent mixing semantically different values
- `api-typestate` - Use typestate pattern to encode state machine invariants in the type system
- `api-parse-dont-validate` - Parse into validated types at boundaries
- `api-must-use` - Mark types and functions with `#[must_use]` when ignoring results is likely a bug
- `api-from-not-into` - Implement `From<T>`, not `Into<U>` - From gives you Into for free
- `api-default-impl` - Implement `Default` for types with sensible default values
- `api-common-traits` - Implement standard traits (Debug, Clone, PartialEq, etc.) for public types
- `api-avoid-statics` - Pass correctness-relevant state explicitly instead of keeping it in a library's `static` items

**Numeric & Arithmetic Safety**

- `num-overflow-explicit` - Handle integer overflow explicitly: `checked_`/`saturating_`/`wrapping_`/`overflowing_`
- `num-cast-try-from` - Convert numbers with `From` for widening and `TryFrom` for narrowing; keep `as` for casts you know are lossless or intentionally truncating
- `num-float-compare` - Compare floats with a tolerance and order them with `total_cmp`; `==` on computed floats is almost always wrong
- `num-saturating-clamp` - Bound values with `clamp` and saturating arithmetic
- `num-nonzero` - Use `NonZero*` types to forbid zero and unlock the niche optimization

**Type Safety**

- `type-newtype-ids` - Wrap IDs in newtypes: `UserId(u64)`
- `type-newtype-validated` - Use newtypes to enforce validation at construction time
- `type-enum-states` - Use enums for mutually exclusive states
- `type-option-nullable` - Use `Option<T>` for values that might not exist
- `type-result-fallible` - Use `Result<T, E>` for operations that can fail
- `type-phantom-marker` - Use `PhantomData` to express type relationships without runtime cost
- `type-never-diverge` - Use `!` (never type) for functions that never return (`!` as a type: Rust 1.100+)
- `type-generic-bounds` - Add trait bounds only where needed, prefer where clauses for readability
- `type-no-stringly` - Model fixed value sets as enums and semantic values as validated newtypes, and parse strings once at the boundary
- `type-deref-coercion` - Implement `Deref`/`DerefMut` only for smart-pointer and transparent wrapper types
- `type-display-vs-debug` - Use `Display` for user-facing output and `Debug` for diagnostics; never swap them

**Trait & Generics Design**

- `trait-dyn-vs-generic` - Default to generics and `impl Trait`; use `dyn Trait` only for mixed types, runtime choice, or plug-ins

**Conversions**

- `conv-tryfrom-fallible` - Implement `TryFrom` for fallible conversions instead of ad-hoc conversion functions
- `conv-fromstr-parsing` - Implement `FromStr` to enable `str::parse` for string-to-type conversions
- `conv-asmut-mutable` - Accept `impl AsMut<T>` for flexible mutable borrowed inputs instead of concrete mutable references

**Const & Compile-Time**

- `const-block` - Use inline `const { }` blocks for compile-time evaluation and assertions
- `const-fn` - Make functions `const fn` when they can run at compile time
- `const-generics` - Parameterize over values with const generics `<const N: usize>`
- `const-vs-static` - Use `const` for an inlined value and `static` for a single addressed instance

**Collections**

- `coll-binaryheap` - Use `BinaryHeap` for a priority queue or repeated max-extraction
- `coll-map-choice` - Pick the map by access pattern: `HashMap` (fast, unordered), `BTreeMap` (sorted / range queries), `IndexMap` (insertion order)
- `coll-seq-choice` - Default to `Vec`; use `VecDeque` for queue/deque behaviour; avoid `LinkedList`
- `coll-set-membership` - Use `HashSet`/`BTreeSet` for membership tests and dedup, not linear `Vec::contains`

**Naming Conventions**

- `name-as-free` - Use the `as_` prefix for free, borrowed-to-borrowed conversions
- `name-to-expensive` - Use `to_` prefix for expensive conversions that allocate or compute
- `name-into-ownership` - Use `into_` prefix for ownership-consuming conversions
- `name-no-get-prefix` - Omit get_ prefix for simple getters
<!-- rule-files:end -->
