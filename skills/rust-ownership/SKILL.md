---
name: rust-ownership
description: Ownership, borrowing and lifetimes in Rust - fixing borrow-checker, lifetime, move and Send/Sync errors by restructuring instead of cloning, choosing between &T, Cow, Box, Rc, Arc, Cell/RefCell, Mutex and RwLock, and closures that capture the right things. Use whenever the compiler complains about borrows, lifetimes, moves or Send, and whenever you are about to add .clone() to make code compile.
---

# Ownership and borrowing

A borrow-checker error is usually a real question in disguise: who owns this value, and for how
long? Answer the question; don't silence it.

## Before you clone

A `.clone()` added only to make an error go away hides an ownership problem (`rust-idiomatic`,
anti-patterns). Try these first, roughly in this order:

1. **Borrow instead of owning.** Parameters take `&str`, `&[T]`, `&Path`. Clone only to store a
   value, send it to another task, or share it through `Arc`.
2. **Shorten the borrow.** Finish with a reference before you mutate: copy out what you need
   into a local, let the borrow end, then mutate.
3. **Split the borrow.** Borrowing two fields separately works where borrowing `self` twice
   doesn't. A struct that keeps causing this may want to be two structs.
4. **Move the value out.** `mem::take`, `mem::replace` and `Option::take` move a value out from
   behind `&mut` without copying it.
5. **Pass ownership.** If the callee keeps the value, take `T` by value and let the caller decide
   whether to clone.

Cloning is fine when the value is cheap to copy (an `Arc`, an ID, a small struct) and the
alternative would be harder to read. Then just clone.

## Choosing a pointer

| Need | Use |
|---|---|
| Read access for a while | `&T` |
| Sometimes borrowed, sometimes owned | `Cow<'_, T>` |
| One owner, on the heap (large or recursive) | `Box<T>` |
| Shared and read-only, across threads | `Arc<T>` (one thread: `Rc<T>`) |
| Shared and mutable, across threads | a `Mutex` or `RwLock` inside your own type, never `Arc<Mutex<T>>` in a public signature (`rust-idiomatic`); often a channel that owns the state is simpler (`rust-async`) |
| Mutation behind `&self`, one thread | `Cell` / `RefCell` |

In async code, never hold a lock guard across `.await` (`rust-async`).

## Lifetimes

Let elision do the work. Add explicit lifetimes only when the compiler asks, and name them after
what they borrow from (`'src`, `'de`) when there is more than one. A struct that holds a
reference ties its users to that lifetime: long-lived types usually own their fields.

## Send and Sync errors

"future cannot be sent between threads safely" names the culprit: a value that isn't `Send`
(`Rc`, `RefCell`, a `std` lock guard) is alive across an `.await`. Drop it before the await, or
use the thread-safe type. Don't wrap things in `Arc<Mutex<…>>` until the error goes away.

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

**Ownership & Borrowing**

- `own-borrow-over-clone` - Borrow with `&T` and clone only to store, send across threads, or share via `Arc`
- `own-slice-over-vec` - Take `&[T]`, `&str`, and `&Path` in parameters, not `&Vec<T>`, `&String`, or `&PathBuf`
- `own-cow-conditional` - Use `Cow<'a, T>` for conditional ownership
- `own-arc-shared` - Use `Arc<T>` for thread-safe shared ownership
- `own-rc-single-thread` - Use `Rc<T>` for shared ownership in single-threaded contexts
- `own-refcell-interior` - Use `RefCell<T>` for interior mutability in single-threaded code
- `own-mutex-interior` - Use `Mutex<T>` for interior mutability across threads
- `own-rwlock-readers` - Use `RwLock<T>` when reads significantly outnumber writes
- `own-copy-small` - Implement `Copy` for small, simple types
- `own-clone-explicit` - Use explicit `Clone` for types where copying has meaningful cost
- `own-move-large` - Move large types instead of copying; use `Box` if moves are expensive
- `own-lifetime-elision` - Rely on lifetime elision rules; add explicit lifetimes only when required

**Memory Optimization**

- `mem-take-replace` - Use `mem::take` / `mem::replace` to move a value out of a `&mut` without cloning
- `mem-drop-order` - Know and control drop order: struct fields drop top-to-bottom, locals in reverse

**Closures**

- `closure-fn-trait-bounds` - Require the least restrictive `Fn` trait a callback needs (`FnOnce` ⊇ `FnMut` ⊇ `Fn`)
- `closure-impl-fn-return` - Return closures as `impl Fn`/`FnMut`/`FnOnce`, not `Box<dyn Fn>`
- `closure-move-capture` - Use `move` for closures that outlive the current scope; clone before `move` to keep the original
- `closure-static-vs-dyn` - Accept `impl Fn` (generic) for hot callbacks; use `&dyn Fn`/`Box<dyn Fn>` to cut code size or to store them
- `closure-disjoint-capture` - Capture only what you use; lean on edition-2021 disjoint closure captures
<!-- rule-files:end -->
