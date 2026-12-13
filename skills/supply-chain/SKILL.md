---
name: supply-chain
description: Adding, updating and vetting Rust dependencies - std and existing crates first, a new crate is the developer's decision, one dependency change per step, Cargo.lock with --locked, cargo-deny for vulnerabilities, licenses and sources, and a cooldown for fresh releases. Use when adding, removing or upgrading a dependency, touching Cargo.toml or Cargo.lock, or setting up dependency checks in CI.
---

# Supply chain

Every dependency is someone else's code that runs in our build (build scripts, proc macros) and
in production — and one more thing for teammates to learn. Adding one is a design decision, and
the developer makes it.

## Before adding a crate

1. **Can std do it?** `std::sync::LazyLock`/`OnceLock` (not `once_cell`/`lazy_static`),
   `std::thread::scope`, iterator adapters, `std::time`… Check before reaching for a crate.
2. **Does a crate we already have do it?** `cargo tree -i <crate>` shows whether something is
   already in the graph.
3. **If a new crate is needed, present it as an option** (AGENTS.md: discuss first) with:
   - what it gives us that the alternatives don't,
   - who maintains it, when it was last released, and how widely it's used,
   - its license (must be on the `deny.toml` allow list),
   - what it pulls in: new transitive crates, build scripts, proc macros,
   - whether it uses `unsafe` — fine in well-known foundational crates, a reason to look closer
     anywhere else.
4. No git dependencies, and no path dependencies outside the repo, without explicit agreement.

## Adding and updating

- **One dependency change per step**, separate from feature work, with the reason in the commit:
  `build(deps): add serde_path_to_error for field paths in decode errors`.
- Version requirements: plain caret (`"1.4"`). No `"*"`. No upper bounds unless a known breakage
  forces it — and then a comment saying which.
- Enable only the features you use; for heavy crates, `default-features = false` plus what you
  need.
- In a workspace, declare versions once in `[workspace.dependencies]` and use
  `foo.workspace = true` in the members.
- Targeted updates: `cargo update -p <crate>`. A full `cargo update` is its own step, never mixed
  with code changes. Read the changelog for major version bumps.
- `Cargo.lock` is committed. Builds in `just verify` and CI use `--locked`, so a stale lockfile
  fails instead of quietly resolving new versions.

## `cargo deny check` in `just verify` and CI

One tool for known vulnerabilities (RustSec), licenses, banned or duplicate crates, and allowed
sources. Starter `deny.toml`:

```toml
[graph]
all-features = true

[advisories]
# Known vulnerabilities always fail. Ignoring one needs an id, a reason and a date to revisit.
yanked = "deny"
ignore = [
    # { id = "RUSTSEC-0000-0000", reason = "only affects X, which we don't use; revisit 2027-03" },
]

[licenses]
# The allow list is a policy decision: agree on it with whoever owns licensing.
allow = [
    "MIT", "Apache-2.0", "Apache-2.0 WITH LLVM-exception", "BSD-2-Clause", "BSD-3-Clause",
    "ISC", "Unicode-3.0", "Zlib",
]
confidence-threshold = 0.9

[licenses.private]
ignore = true                   # our own unpublished crates need no license field

[bans]
multiple-versions = "warn"
wildcards = "deny"
allow-wildcard-paths = true     # path dependencies between our own crates are fine

[sources]
unknown-registry = "deny"
unknown-git = "deny"
```

## Cooldown for fresh releases (Rust 1.100+)

Malicious releases are usually found and yanked within days. Tell Cargo not to pick versions
younger than a week, in the checked-in `.cargo/config.toml`:

```toml
[registry]
global-min-publish-age = "7 days"
```

Versions already in `Cargo.lock` aren't affected. For an urgent security fix, override it for
that one update and say so in the commit:
`CARGO_REGISTRY_GLOBAL_MIN_PUBLISH_AGE=0 cargo update -p <crate>`. Older toolchains ignore the
setting.

## Restricted networks and SBOMs

- If builds can't reach crates.io, Cargo points at an internal mirror (`[source.crates-io]
  replace-with = …` in `.cargo/config.toml`) or uses `cargo vendor`. That's a platform decision:
  follow what the repo already does, and don't set one up unasked.
- When an SBOM is required, `cargo cyclonedx` generates one from the lockfile. It belongs in the
  release pipeline, not in `just verify`.

## Rules for the agent

- Don't add, remove or upgrade a dependency without the developer's agreement. Propose it as an
  option, with the facts above.
- Don't run `cargo update` without `-p` unless that is the agreed step.
- Never silence a `cargo deny` finding yourself — no new `ignore` entry, license exception or ban
  skip. Report it, lay out the options, and let the developer decide; the reason goes into
  `deny.toml`.
- `cargo install` only with `--locked`.

## Review checklist

- [ ] New or changed dependency agreed, in its own step, with the reason in the commit message
- [ ] std or an existing crate couldn't do the job
- [ ] `cargo deny check` passes; any new ignore or exception has a reason and a date
- [ ] `Cargo.lock` committed; `--locked` in verify and CI
- [ ] Only the features we use are enabled

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

**Project Structure**

- `proj-workspace-deps` - Use workspace dependency inheritance for consistent versions across crates
- `proj-build-rs-minimal` - Keep `build.rs` minimal, deterministic, and idempotent
- `proj-dependency-cooldown` - Set a minimum publish age so the resolver skips brand-new dependency versions (Rust 1.100+)

**Clippy & Linting**

- `lint-cargo-lints` - Configure Cargo's own lints in `[lints.cargo]` and deny unused dependencies (Rust 1.100+)
<!-- rule-files:end -->
