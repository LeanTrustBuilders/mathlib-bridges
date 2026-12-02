# mathlib-bridges

Bridges between the old and the new versions of Mathlib's (and Lean core's) rewritten definitions, so
that reviews of declarations resting on them can be carried to the new version.

When a definition is rewritten, everything above it changes meaning hash, and a review of anything
above it reads as stale underneath. A **bridge** is a theorem that the old version of the definition
equals the new one. With bridges for the rewritten definitions under a review, the review can be
carried to the new version.

## Layout

```
MathlibBridges/From<commit>.json   the cone: the old versions' kernel terms, from Mathlib <commit>
MathlibBridges/From<commit>.lean   bridge_import of the cone, and the bridges proved so far
lake-manifest.json                 pins the Mathlib the bridges lead into
```

`bridge_import` (TrustAnnotations) rebuilds each old constant `c` as `MathlibBridges.From<commit>.OLD.c`
and, for each declaration the cone marks, adds a goal `MathlibBridges.From<commit>.goal.c`:
`∀ args, OLD.c args = c args`. A goal is recorded with the old version's meaning hash: in this
repository's dataset, the `OLD` copy has that hash exactly when it is the old version. A bridge is a
theorem `@[bridge] theorem …bridge.c : …goal.c`.

Only the bridges into the pinned Mathlib are here: when the pin moves, the modules into the previous
one are removed, and stay in the history and in the dataset release of their commit.

## Adding a bridge

The goals without a bridge are the open ones. To close one, open a pull request that adds a theorem to
its module:

```lean
@[bridge] theorem MathlibBridges.From<commit>.bridge.c : _root_.MathlibBridges.From<commit>.goal.c := by
  …
```

`@[bridge]` checks that the theorem's type is the goal. A pull request may only add `@[bridge]` or
`@[bridge_refuted]` theorems; the cone files, the goals and the pins are generated.

## Datasets

Every commit of `main` is extracted (trust-extract) and published as the release `dataset-<commit12>`,
which records each goal, each bridge and the meaning hash of each `OLD` copy.
