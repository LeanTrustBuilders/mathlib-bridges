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

The goals without a bridge are the open ones: each has an issue labelled
[`open bridge`](https://github.com/LeanTrustBuilders/mathlib-bridges/issues?q=is%3Aissue+is%3Aopen+label%3A%22open+bridge%22),
with the theorem to prove. To close one, open a pull request that appends to its module

```lean
@[bridge] theorem MathlibBridges.From<commit>.bridge.c : _root_.MathlibBridges.From<commit>.goal.c := by
  …
```

or, when the two versions differ, `@[bridge_refuted]` with `¬ _root_.MathlibBridges.From<commit>.goal.c`.
`@[bridge]` checks that the theorem's type is the goal. The pull request is merged automatically
when the module builds, every bridge rests on Lean's standard axioms only, and it only appends
`@[bridge]` or `@[bridge_refuted]` theorems (no `set_option`, no definitions, no other file): the
cone files, the goals and the pins are generated.

A definition can be **characterized** instead, in
[mathlib-catalogue](https://github.com/LeanTrustBuilders/mathlib-catalogue): a theorem, proved on both
Mathlibs, that it is the one object with a property. It carries the same reviews without the old version,
which helps when the old version cannot be rebuilt, its cone holding a structure that changed.

## How it moves

`bump.yml` checks daily whether the library it serves (LeanMachineLearning/LML) has moved to a newer
Mathlib. When it has, [bridge-gen](https://github.com/LeanTrustBuilders/bridge-gen) lists the Mathlib
and Lean core declarations rewritten under the library's declarations, computes their cone from the
Mathlib pinned here, moves the pin, replaces the module by one from that Mathlib, and proves what the
proof ladder can, and it is merged once it builds. A declaration
whose cone holds a changed structure, inductive type or opaque constant cannot be bridged, and the
pull request names it.

A GitHub App is optional. With one (its id and private key the secrets `BRIDGES_APP_ID` and
`BRIDGES_APP_KEY`, its login the variable `BRIDGES_BOT`), the bot opens the bump's pull request and
merges it once it builds. Without one, the workflows' own token pushes a branch, starts its Build,
and merges it if it passes; contributions are merged the same way. `BRIDGES_LIBRARY`, when set,
names another library (the repository of its dataset releases).

## Datasets

Every commit of `main` is extracted (trust-extract) and published as the release `dataset-<commit12>`,
which records each goal, each bridge and the meaning hash of each `OLD` copy. Evidence stores whose
`store.json` lists this repository carry their reviews with it (S3's carries).
