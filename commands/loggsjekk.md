---
description: Revider logging og feil-output for lekkasjer OG manglende kontekst
agent: logging-auditor
subtask: true
---

Audit for both failure modes, per your checklist and the `observability` skill: leaks (secrets,
personal content) and missing context (no IDs, lost cause chains, generic messages). IDs are not
leaks. Scope: $ARGUMENTS (if empty: the current uncommitted diff; if that is also empty: the
crate's error types and every `tracing::` call site).
