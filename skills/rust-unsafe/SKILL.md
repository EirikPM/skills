---
name: rust-unsafe
description: Unsafe Rust and FFI - when unsafe is acceptable at all, SAFETY comments, keeping unsafe blocks small and safe wrappers sound, MaybeUninit, repr(transparent), Rust 2024 unsafe extern blocks and unsafe attributes, manual Send/Sync impls, Miri in CI. Our services forbid unsafe_code; use when the developer has agreed to unsafe code (FFI, a measured hot spot) or when reviewing unsafe code in a dependency.
---

# Unsafe code

Our services build with `unsafe_code = "forbid"` (the lint set in `rust-readability`). So writing
`unsafe` is a design decision for the developer, never something to slip in.

1. **Propose it first** (AGENTS.md: discuss before implementing): why safe Rust can't do it,
   which invariants the code relies on, and how they'll be tested. A well-known crate that already
   wraps the unsafe part is usually the better option (`supply-chain`).
2. **Isolate it.** One small module or crate with a safe public API. `forbid` can't be relaxed
   further down, so that crate gets its own `[lints]` table with `unsafe_code = "deny"`, and only
   the module that needs it gets `#[expect(unsafe_code, reason = "…")]`.
3. **Make every block reviewable.** A `// SAFETY:` comment on each block saying why each
   invariant holds, and a `# Safety` section on each `unsafe fn` saying what the caller must
   guarantee.
4. **Run Miri** on that crate in CI (`cargo miri test`).

Reviewing a dependency's unsafe code, look for the same things: blocks without SAFETY comments,
large unsafe blocks, and safe functions that some input could drive into undefined behavior.

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

**Unsafe Code**

- `unsafe-safety-comment` - Write a `// SAFETY:` comment above every `unsafe` block and a `# Safety` section in every `unsafe fn`
- `unsafe-minimize-scope` - Keep `unsafe` blocks as small as possible — mark only the operation that requires unsafety, not the surrounding safe code
- `unsafe-miri-ci` - Run `cargo miri test` in CI for every crate that contains `unsafe` code
- `unsafe-maybeuninit` - Use `MaybeUninit<T>` for uninitialized memory; never use `mem::uninitialized()` or `mem::zeroed()` for types with validity invariants
- `unsafe-extern-block` - In Rust 2024, wrap `extern` blocks in `unsafe extern { }` and annotate each item as `safe` or `unsafe`
- `unsafe-send-sync-manual` - Document the invariants when manually implementing `Send` or `Sync`; prefer letting the compiler derive them automatically
- `unsafe-no-mangle-unsafe` - In Rust 2024, write `#[unsafe(no_mangle)]`, `#[unsafe(export_name = "...")]`, and `#[unsafe(link_section = "...")]` — not the bare attribute forms
- `unsafe-sound-abstractions` - Keep every safe function sound: no input to it may cause undefined behavior. Mark functions `unsafe` only when the caller must uphold a UB-relevant invariant

**Type Safety**

- `type-repr-transparent` - Use `#[repr(transparent)]` for newtypes in FFI contexts

**Documentation**

- `doc-safety-section` - Include `# Safety` section for unsafe functions

**Clippy & Linting**

- `lint-unsafe-doc` - Require documentation for unsafe blocks
<!-- rule-files:end -->
