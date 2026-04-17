# rules_rust crate_universe emits dangling aliases for workspace members that have a `build.rs`

Minimal reproducer for a bug in rules_rust's `crates_vendor`.

## Summary

When a Cargo workspace member has a `build.rs` **and** a library crate-type
(rlib / dylib / proc-macro — anything that yields a `library_target_name`),
`crates_vendor` emits an `alias` in the generated "Workspace Member
Dependencies" block pointing at `@crate_index__<name>-<version>//:<target>` —
an external repo that is **never generated** for path-dep workspace members.

The alias is dangling. Nothing fails to build until something actually
depends on it (alias resolution in bazel is lazy), but the alias is noise at
best and a latent time-bomb at worst.

## Repro

```
bazel run //:update-repos
cat crates/BUILD.bazel
```

The generated `crates/BUILD.bazel` contains:

```starlark
# Workspace Member Dependencies
alias(
    name = "crate_with_buildrs-0.1.0",
    actual = "@crate_index__crate_with_buildrs-0.1.0//:crate_with_buildrs",
    tags = ["manual"],
)

alias(
    name = "crate_with_buildrs",
    actual = "@crate_index__crate_with_buildrs-0.1.0//:crate_with_buildrs",
    tags = ["manual"],
)
```

There is **no** alias for `crate_without_buildrs`, despite it having the same
`crate-type = ["rlib", "staticlib"]`. The only difference between the two is
the presence of a `build.rs`.

The referenced `@crate_index__crate_with_buildrs-0.1.0` repo does not exist
— path-dep workspace members are not splic'd into external repos.

## Root cause

In [`crate_universe/src/context/crate_context.rs`](https://github.com/bazelbuild/rules_rust/blob/main/crate_universe/src/context/crate_context.rs) (around line 499 on `main`):

```rust
let build_script_attrs = if let Some(target) = build_script_target {
    // Track the build script dependency
    common_attrs.deps.insert(
        CrateDependency {
            id: current_crate_id,   // ← self-reference
            target: target.crate_name.clone(),
            alias: None,
            local_path: ...,
        },
        None,
    );
    ...
```

The self-reference intended for wiring up the build-script rule is inserted
into `common_attrs.deps`. This field is read by
[`context.rs::workspace_member_deps()`](https://github.com/bazelbuild/rules_rust/blob/main/crate_universe/src/context.rs), which collects the deps of every workspace
member and feeds them into the alias emission loop in
[`rendering.rs`](https://github.com/bazelbuild/rules_rust/blob/main/crate_universe/src/rendering.rs) (around line 204):

```rust
for dep in context.workspace_member_deps() {
    let krate = &context.crates[&dep.id];
    ...
    if let Some(library_target_name) = &krate.library_target_name {
        ...
        dependencies.push(Alias {
            rule: alias_rule.rule(),
            name: format!("{}-{}", krate.name, krate.version),
            actual: self.crate_label(
                &krate.name,
                &krate.version.to_string(),
                library_target_name,
            ),
            ...
```

The emission is gated only on `library_target_name.is_some()`. For a
workspace member with both a `build.rs` and a library crate-type, the
self-ref passes the gate and a dangling alias is emitted.

## Negative controls

- `crate_without_buildrs`: same crate-types, no `build.rs` → no alias (expected).
- If you remove `rlib` from `crate_with_buildrs` (so only `staticlib` remains
  → `library_target_name = None`), the alias disappears.

## Suggested fix

Either:

1. Skip workspace members themselves in `workspace_member_deps()` — a
   workspace member's own id should not appear in the set of "direct deps of
   workspace members".
2. Track the build-script self-reference in a separate field instead of
   sharing `common_attrs.deps`.

## Environment

- rules_rust 0.69.0 (latest at time of filing; also reproduces on 0.61.0 and
  on `main` at the time this repo was created)
- bazel 8.x via bzlmod
- darwin-aarch64 (also reproduces on linux; bug is in metadata handling, not
  platform-specific)
