---
name: rust-serde
description: Serde for wire formats - DTO structs for NATS messages, HTTP bodies and config files, field naming with rename_all, optional and defaulted fields for compatible format changes, enum tagging, flatten, custom (de)serializers, when deny_unknown_fields and try_from fit, and keeping serde out of domain types. Use when writing or changing anything that derives Serialize or Deserialize, or a message format shared with another service.
---

# Serde and wire formats

A serialized struct is a contract with whoever is on the other side: another service, a stored
message, a config file someone edits by hand. Two rules keep that contract cheap to live with.

**Wire types are not domain types.** Deserialize into a DTO in the infrastructure layer and
convert it with `TryFrom` (`rust-architecture`). The domain type's constructor stays the only way
to create one, and serde stays out of the domain layer.

**Change formats compatibly.** Producers and consumers deploy at different times.

- Adding a field: give it `#[serde(default)]` or make it an `Option`, so older messages still
  decode.
- Removing or renaming a field: first stop reading it, deploy, then stop writing it. That's two
  steps (`incremental-delivery`).
- Messages from other services: no `deny_unknown_fields`, or the producer's next additive change
  makes every message fail. Use it for config files and inputs you own.
- Enums: choose the tagging once (e.g. `#[serde(tag = "type")]`), and decide explicitly what an
  unknown variant should do.

Name fields the way the wire does with `#[serde(rename_all = "camelCase")]` on the DTO, rather
than renaming Rust fields one by one.

`serde_json` errors repeat the input, which can be personal content. When decoding outside
messages, report the field path instead (`serde_path_to_error`, see `observability`).

<!-- rule-files:start -->
## Rule files

Details and examples for specific cases, from the shared rule library (`rust-rules`). Open a
rule only when its case comes up: `../rust-rules/rules/<id>.md`, relative to this skill's
folder (normally `~/.config/opencode/skills/rust-rules/rules/<id>.md`). Where a rule and this
skill disagree, this skill wins. Rule examples are kept short and often `unwrap()` or skip
error context; real code follows `rust-error-design`.

- `serde-rename-all` - Match the external naming convention with `#[serde(rename_all = ...)]`
- `serde-default-compat` - Use `#[serde(default)]` for optional and backward-compatible fields
- `serde-skip-empty` - Omit empty fields with `skip_serializing_if`
- `serde-flatten` - Inline nested structs or capture extra keys with `#[serde(flatten)]`
- `serde-enum-representation` - Choose enum tagging deliberately: externally, internally, adjacently tagged, or untagged
- `serde-deny-unknown-fields` - Reject unexpected keys with `#[serde(deny_unknown_fields)]`
- `serde-custom-with` - Customize a field's (de)serialization with `with` / `serialize_with` / `deserialize_with`
- `serde-try-from-validate` - Validate while deserializing with `#[serde(try_from = "Raw")]`
<!-- rule-files:end -->
