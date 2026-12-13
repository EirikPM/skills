---
name: rust-performance
description: Making Rust code faster once a profile shows where the time goes - allocations (with_capacity, buffer reuse, SmallVec, Bytes, boxed slices), iterator patterns, hashing, I/O buffering, the release profile (LTO, codegen-units, PGO), inlining and cold paths, SIMD and cache-friendly layout, benchmarks with criterion. Use when there is a measured hot spot or a stated performance requirement; ordinary code follows rust-readability instead.
---

# Performance

Most code in a service is not on a hot path, and readable code is fast enough there. Performance
work starts with a measurement and ends with one. Without a measurement, `rust-readability` wins.

## Order of work

1. **Measure under a realistic load** (`perf-profile-first`): a profiler (`cargo flamegraph`,
   `perf`, `samply`) or a benchmark that reproduces the case. Write the number down.
2. **Fix the algorithm or the I/O first.** An N+1 query, a missing index, a lock held too long
   or a missing batch costs more than everything below combined.
3. **Then allocation and copying in the measured spot**: `with_capacity`, reused buffers,
   borrowing instead of cloning, `Bytes` for shared payloads.
4. **Then the build**: release profile, LTO, `codegen-units = 1`, PGO for CPU-bound binaries.
5. **Measure again.** Keep the change only if the number moved, and put both numbers in the
   commit message.

## Keeping it honest

- One optimization per step, each with its own measurement (`incremental-delivery`).
- If an optimization makes the code harder to read, a comment says why, with the numbers.
- New crates (`smallvec`, `ahash`, `mimalloc`, `bumpalo`, …) are dependency decisions for the
  developer (`supply-chain`).
- Faster hashers give up HashDoS resistance: never use them for maps keyed by outside input.
- `target-cpu=native` and PGO tie a binary to a CPU or a workload. Agree on them with whoever
  runs the deployment.

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

**Memory Optimization**

- `mem-with-capacity` - Use `with_capacity()` when size is known
- `mem-smallvec` - Use `SmallVec` for usually-small collections
- `mem-arrayvec` - Use `ArrayVec<T, N>` for fixed-capacity collections that never heap-allocate
- `mem-box-large-variant` - Box large enum variants to reduce overall enum size
- `mem-boxed-slice` - Use `Box<[T]>` instead of `Vec<T>` for fixed-size heap data
- `mem-thinvec` - Use `ThinVec<T>` for nullable collections with minimal overhead
- `mem-clone-from` - Use `clone_from()` to reuse allocations when repeatedly cloning
- `mem-reuse-collections` - Clear and reuse collections instead of creating new ones in loops
- `mem-avoid-format` - Use string literals or `&'static str` where the text is fixed; reserve `format!()` for text that varies
- `mem-write-over-format` - Write into a reused buffer with `write!()` instead of calling `format!()` in loops and hot paths
- `mem-arena-allocator` - Use arena allocators for batch allocations (Allocator API: Rust 1.100+)
- `mem-zero-copy` - Use zero-copy patterns with slices and `Bytes`
- `mem-compact-string` - Use compact string types for memory-constrained string storage
- `mem-smaller-integers` - Use appropriately-sized integers to reduce memory footprint
- `mem-assert-type-size` - Use static assertions to guard against accidental type size growth
- `mem-allocator-api` - Use the stable `Allocator` trait with `Vec::new_in` and `Box::new_in` to control where a collection allocates (Rust 1.100+)
- `mem-global-allocator` - For allocation-heavy applications, try a different global allocator and keep it only if benchmarks improve
- `mem-shrink-to-fit` - Call `shrink_to_fit()` on large, long-lived collections that were built by pushing

**Compiler Optimization**

- `opt-inline-small` - Use `#[inline]` for small hot functions
- `opt-inline-always-rare` - Use `#[inline(always)]` sparingly—only for critical hot paths proven by profiling
- `opt-inline-never-cold` - Move error, panic, and fallback paths into `#[cold]` `#[inline(never)]` functions so hot code stays small
- `opt-likely-hint` - Use code structure to hint at likely branches; use intrinsics on nightly (intrinsics are nightly)
- `opt-lto-release` - Enable LTO in release builds
- `opt-codegen-units` - Set `codegen-units = 1` for maximum optimization in release builds
- `opt-pgo-profile` - Use Profile-Guided Optimization (PGO) for maximum performance
- `opt-target-cpu` - Use `target-cpu=native` for maximum performance on known deployment targets
- `opt-bounds-check` - Use iterators and patterns that eliminate bounds checks in hot paths
- `opt-simd-portable` - Use portable SIMD for vectorized operations across architectures (std::simd is nightly)
- `opt-cache-friendly` - Organize data for cache-efficient access patterns

**Testing**

- `test-criterion-bench` - Use `criterion` for benchmarking

**Performance Patterns**

- `perf-iter-over-index` - Iterate with `iter()`, `iter_mut()`, `zip` and adapters instead of indexing in a `0..len` loop
- `perf-iter-lazy` - Keep iterators lazy, collect only when needed
- `perf-collect-once` - Chain iterator adapters and collect once at the end, or not at all
- `perf-entry-api` - Use entry API for map insert-or-update
- `perf-drain-reuse` - Use drain to reuse allocations
- `perf-extend-batch` - Use extend for batch insertions
- `perf-chain-avoid` - Use a single iterator or an explicit loop in hot loops; `chain` adds a branch per item
- `perf-black-box-bench` - Use black_box in benchmarks
- `perf-release-profile` - Optimize release profile settings
- `perf-profile-first` - Profile under a realistic workload, then optimize only the measured hot spot
- `perf-ahash` - Use a faster hasher (`ahash` / `FxHashMap`) when DoS resistance is not needed
- `perf-io-buffering` - Wrap `Read`/`Write` in `BufReader`/`BufWriter` for many small operations
<!-- rule-files:end -->
