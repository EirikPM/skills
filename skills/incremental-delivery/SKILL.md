---
name: incremental-delivery
description: Workflow for delivering work as a series of small, coherent, individually deployable changes - features, fixes and refactorings alike. Step definition, slicing techniques (parallel change, strangler fig, Mikado), and commit discipline. Use when planning any multi-step piece of work, deciding how to slice a change, or when a change is growing beyond one reviewable step.
---

# Incremental delivery

The developer stays in the driver's seat. All work — features, fixes, refactorings — is delivered
as a series of **steps**; after each step the developer commits and (often) deploys before the
next one starts. Never run ahead.

## The contract

1. Propose a numbered step plan (each step independently shippable, riskiest assumptions first).
2. Get agreement on the plan — and on the design, per the discussion-first protocol.
3. Implement **exactly one step**. Stop. Propose a commit message. Wait.
4. The developer commits/deploys. Only then does the next step begin.

If mid-step you discover the step is bigger than planned: **stop and say so**. Re-slice rather
than pushing through. A half-done big step is worth less than a finished small one.

## Definition of a step

A step is done when ALL of these hold — otherwise it is either unfinished or two steps:

- [ ] Single concern — describable in one sentence without "and"
- [ ] ≤ ~200 changed lines (soft limit; mechanical renames may exceed it, but then contain *only* the rename)
- [ ] `cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test` all pass
- [ ] Deployable on its own: the system works with this commit as HEAD
- [ ] Reversible: a plain `git revert` is safe
- [ ] Refactor **or** behavior change — never both in one step

## Small steps are not minimal designs

Step size limits how much you *ship at once* — never how well you *think*. "The minimal change"
and "the right change, delivered minimally" are different things:

- **Wrong:** the requirement doesn't fit the current structure, so wedge it in with a flag
  parameter to keep the diff small. The diff is small; the damage compounds with every bolt-on.
- **Right:** conclude the structure must change, discuss it with the developer (the fit-analysis
  in AGENTS.md), and deliver the agreed restructure as a series of small steps via parallel
  change.

When a step keeps wanting to grow, or the same "small tweak" recurs across call sites, that is
data: the requirement may belong to a class the current structure doesn't serve. Surface it as a
discovered prerequisite (a Mikado node) and re-plan — never quietly downgrade the design to
preserve the step size.

## Slicing techniques

**Parallel change (expand → migrate → contract)** — the default for changing any API, type or
schema that has callers:

1. *Expand*: add the new form alongside the old (new function, new column, new error type). Old
   callers untouched. Ship.
2. *Migrate*: move callers over, one or a few per step. Each migration ships independently.
3. *Contract*: delete the old form. Ship.

This is how you replace something like a central `diagnostics.rs` or `code()`/`retry_policy()`
methods without a big bang: add the edge's `is_permanent()` next to the old classifier (expand),
move one call site at a time over to it (migrate), delete the classifier and the methods when
nothing references them (contract).

**Strangler fig** — for replacing a whole module/subsystem: build the replacement next to the old
one behind the same interface, route traffic over gradually (config flag or call-site by
call-site), delete the old when dark.

**Mikado method** — when a change keeps revealing prerequisites: attempt the change, note what
breaks as prerequisite nodes, **revert**, do the leaf prerequisites first (each as its own shipped
step), then retry the original change. Keep the discovered graph in the plan; never leave the tree
red between steps.

**Characterization tests first** — before refactoring code with thin coverage, add tests that pin
current behavior (including current bugs). They are the safety net that makes the small steps fast.

**Feature flags / config switches** — when a step changes runtime behavior that is risky, ship it
dark behind a flag; flipping the flag is its own trivially-revertible step.

## Commit discipline

- Conventional commits, imperative mood, scoped:
  `refactor(ingest): flytt ack-beslutningen til konsumenten`
  `feat(ingest): term poison messages i stedet for nak`
- The commit body states *why*, and which step of the plan this is.
- Mechanical changes (rename, move, rustfmt) get their own commits so reviews of semantic changes
  stay small.

## Keeping the plan honest

If a `PLAN.md` exists in the repo, it is the source of truth: tick off completed steps, add
discovered prerequisites (Mikado nodes) as new steps, and re-order when reality disagrees with the
plan. The plan changing is normal; the plan being silently ignored is not.
