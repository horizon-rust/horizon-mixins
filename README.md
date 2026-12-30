# horizon-mixins

A stable-Rust CLI for deterministic, build-time source mixins for [Horizon](https://github.com/horizon-rust/horizon).

[Horizon](https://github.com/horizon-rust/horizon) · [Docs](https://playhorizon.dev/docs/) · [Modding Roadmap](https://playhorizon.dev/docs/modding-roadmap) · [Mod Registry](https://playhorizon.dev/mods) · [Native Mixin Guide](https://github.com/horizon-rust/horizon/blob/main/docs/modding/src/concepts/native-route/2-mixins.md)

> **Security note:** Native mods run with your user privileges.

## How Horizon uses `horizon-mixins`

Horizon supports [`[[native.mixin]]`](https://github.com/horizon-rust/horizon/blob/main/docs/modding/src/concepts/native-route/2-mixins.md): the launcher copies only targeted functions from the exact game's source into synthetic patch crates, runs `horizon-mixins apply` on those copies, and compiles a function-replacement library against that game's signed, exact-build SDK. The game crates are not rebuilt per mod.

- Normal hooks, Parts, and `[[inject]]` listeners use the shared native/Wasm API; source-level mixins remain a supported, native-only mechanism where those hooks do not suffice.
- Under Horizon's prebuilt-SDK route, `[[native.bridge]]`, `[[native.module]]`, and `[[native.loop]]` are generated directly by Horizon's `horizon-mod-api-gen`, while earlier standalone features (`[[state]]`, `native-hooks.json`, `[[crate]]`, `[[post_build]]`, `native-data/`) are retired or refused by the launcher.
- Always use the `mixins` revision pinned by the game's SDK/template (`crates/horizon-mod-package/src/mixins_tool.rs`), not this repository's moving `main` branch. Where no matching prebuilt exists, the launcher builds this **tool** from source once per pin and platform (not a full-game rebuild or fallback for an unavailable game SDK).

## Capabilities

- **Declarative TOML mods** (`horizon-mixin.toml` + helper `.rs` files)
- **Injection kinds:** `HEAD` (including cancellable `HEAD` and interior cancellation), `BEFORE_CALL`, `AFTER_CALL`, `AFTER_ASSIGN`, `MODIFY_EXPRESSION_VALUE`, `RETURN`, `MODIFY_ARG`, `MODIFY_ARGS`, `MODIFY_CONSTANT`, `MODIFY_VARIABLE`, `WRAP_OPERATION`, and `OVERWRITE`
- **Scoping & state:** lexical local capture, slices, reusable field/method accessor and invoker bridges, namespaced per-instance state (with explicit constructors and serde defaults), lifetime-bearing impl methods, and declarative same-crate support modules
- **Deterministic planning & staging:** JSON plans (schema 5 and 6), atomic Linux staging, and unchanged-file byte/mtime preservation

### Selection & safety rules

- All selectors resolve on the **pristine original AST**. Same-site hooks run by `priority` descending, `mod` ID ascending, then `injection` ID ascending.
- `OVERWRITE` conflicts with every other hook on its function and drops the original body (unsupported syntax in the replaced body is ignored).
- `BEFORE_CALL` requires an exact syntax selector, explicit total `require`, and zero-based `ordinal`. It supports a complete expression statement, plain `let` initializer, or block/function tail; calls nested in larger expressions are rejected to avoid changing temporary drop timing.
- For site-selecting hooks, `?`, `unsafe`, `const`, and calls beneath `&` are checked on the selected site rather than the whole enclosing function (value-wrapping kinds — `WRAP_OPERATION`, `MODIFY_ARG`, `MODIFY_ARGS`, `MODIFY_EXPRESSION_VALUE`, `MODIFY_CONSTANT` — are allowed directly beneath a reference).
- `HEAD`-only hooks (including cancellable `HEAD`) preserve body expression/statement macros such as `format!`, `matches!`, and `vec!`; body-rewriting hooks also accept these three after [input and identity validation](docs/standard-macros.md).
- Async closures, nested items, unsupported macro sites, unresolved `cfg`, generic/unsafe/const targets, and ambiguous source identities are rejected.
- Rust checks privacy, types, and borrowing during `check`; successful planning alone does not guarantee compilation. Broader structural mixins and semantic resolution remain outside the supported contract.

## Standalone tool development

The fixture workflow tests this tool in a small standalone workspace (its `check` command compiling that fixture is **not** Horizon's production mod installation route):

```text
Pristine Cargo workspace + independent mod bundles
    → index source → validate combined plan → transform AST
    → separate staged workspace → cargo test --locked --offline
```

### Workspace crates

| Crate | Role |
| --- | --- |
| `horizon-mixins-core` | Manifests, indexing, planning, diagnostics |
| `horizon-mixins-transform` | AST rewriting |
| `horizon-mixins-cli` | The `horizon-mixins` binary |

Rust `1.95.0` and `Cargo.lock` are pinned. Cargo metadata and builds use offline, locked dependency resolution — run `cargo fetch --locked` once to populate dependencies.

### CLI quick start

Build and run the two-mod base fixture:

```sh
cargo build --locked -p horizon-mixins-cli

./target/debug/horizon-mixins plan \
  --workspace fixtures/game --mods fixtures/mods --out target/plan.json

./target/debug/horizon-mixins apply \
  --workspace fixtures/game --mods fixtures/mods --out target/modded-game

./target/debug/horizon-mixins check \
  --workspace fixtures/game --mods fixtures/mods --out target/modded-game \
  --trust-native-mods
```

- `plan` writes the validated JSON plan to `--out` (a review artifact; the CLI never executes saved plans).
- `apply` and `check` rebuild the plan from pristine source and stage into a separate output directory without touching the original checkout. Existing output directories require the generated stage marker, and unchanged files keep their bytes and mtimes across updates.
- `check` runs the staged workspace's tests and requires explicit `--trust-native-mods`. Use `--package NAME` to scope Cargo to one package and `--target-dir PATH` for a reusable locked target directory (defaults to a stable sibling of the stage).
- Successful commands print JSON to stdout; failures print a structured diagnostic to stderr and exit nonzero.

### Example bundle

A bundle contains `horizon-mixin.toml` and helper `.rs` files:

```toml
[mod]
id = "movement"
version = "0.1.0"
priority = 100

[[injection]]
id = "head"
target = "fixture_game::entity::advance"
kind = "HEAD"
helper = "head.rs"
bindings = [{ name = "entity", ty = "&mut Entity", value = "&mut *entity" }]
```

```rust
// head.rs: compiled as a local function inside the target function.
fn head(entity: &mut Entity) {
    entity.velocity += 3; // Private fields in the target module are accessible.
}
```

In standalone stages, helpers use explicit typed parameter bindings and compile locally in the staged crate without a `game → mod → game` Cargo cycle. Horizon instead compiles targeted copies into a function-replacement library against the exact prebuilt game.

## Fixtures & validation

Run the additional compilation fixtures:

```sh
# Advanced injections (cancellable HEAD, RETURN, MODIFY_ARG, MODIFY_CONSTANT, WRAP_OPERATION)
cargo run --locked -p horizon-mixins-cli -- check \
  --workspace fixtures/advanced --mods fixtures/advanced-mods \
  --out target/advanced-game --trust-native-mods

# Local capture, slices, bridges, MODIFY_ARGS, MODIFY_VARIABLE (schema 5)
cargo run --locked -p horizon-mixins-cli -- check \
  --workspace fixtures/scoped --mods fixtures/scoped-mods \
  --out target/scoped-game --trust-native-mods

# MODIFY_EXPRESSION_VALUE, AFTER_CALL, AFTER_ASSIGN, interior cancellation, per-instance state
cargo fetch --locked --manifest-path fixtures/effects/Cargo.toml
cargo run --locked -p horizon-mixins-cli -- check \
  --workspace fixtures/effects --mods fixtures/effects-mods \
  --out target/effects-game --trust-native-mods

# Named hooks, bundle crates, data/, and post-build steps (schema 6)
cargo run --locked -p horizon-mixins-cli -- check \
  --workspace fixtures/native --mods fixtures/native-mods \
  --out target/native-game --trust-native-mods
```

Run the full validation suite (the same checks run in Linux CI, including the 89-test integration suite covering snapshots, positive/negative compilation, deterministic ordering, immutable originals, stale-source rejection, concurrent checks, and mtime preservation):

```sh
python3 tools/feasibility.py
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
python3 tools/benchmark.py   # fresh target/benchmark; pass --out for another run
```

### Horizon prototype test

An isolated test against the complete `horizon-core` crate from commit `028f60881678a9a0e3e198f693a82858fa475c76` passed, including two independent `HEAD` hooks in `jmath::atan`. Reproduce it against your local clone (exports committed sources into `target/horizon-prototype`, does not edit upstream or build the full game/launcher, and uses no Minecraft assets):

```sh
python3 tools/horizon_prototype.py --horizon /path/to/horizon-checkout
```

## Version highlights

- **0.3.0:** Local capture, slices, reusable field/method bridges, joint argument modification, and local/parameter `STORE` and scalar `LOAD` modification (plan schema 5; regenerate older plans).
- **0.4.0:** Lifetime-bearing impl methods, `HEAD` over preserved closure/`?` bodies, standard macro preservation (`format!`, `matches!`, `vec!`), and declarative same-crate support modules. Used by the [Veinminer port](https://github.com/levzzz5154/horizon-veinminer) (three TOML `HEAD` hooks and one module on the pinned Horizon game).
- **0.5.0:** `MODIFY_EXPRESSION_VALUE`, `AFTER_CALL`, `AFTER_ASSIGN`, interior cancellation, and namespaced per-instance state with explicit constructors and serde defaults.
- **0.6.0:** Named `hook` + `hook_version` from `native-hooks.json`, bundle crates (`[[crate]]`, registry deps restricted to existing `Cargo.lock`), `data/` staged to `native-data/<mod-id>/`, and `[[post_build]]` steps written to `native-post-build.json` for the launcher (never executed by the tool). Plan schema 6.

## Documentation

| Document | Topic |
| --- | --- |
| [docs/mixin-api.md](docs/mixin-api.md) | Mixin manifest & API specification |
| [docs/transformations.md](docs/transformations.md) | AST rewrite semantics |
| [docs/advanced-injections.md](docs/advanced-injections.md) | Advanced injection contracts and examples |
| [docs/scopes-and-bridges.md](docs/scopes-and-bridges.md) | Scoped injections, local capture, slices, and bridges |
| [docs/boundary-head-and-modules.md](docs/boundary-head-and-modules.md) | Boundary `HEAD` and same-crate support modules |
| [docs/standard-macros.md](docs/standard-macros.md) | Standard macro input and identity validation |
| [docs/effects-and-state.md](docs/effects-and-state.md) | Expression-value, after-call/assign, cancellation, and per-instance state |
| [docs/crates-data-and-named-hooks.md](docs/crates-data-and-named-hooks.md) | Named hooks, bundle crates, data, and post-build steps |
| [docs/spongepowered-feature-gaps.md](docs/spongepowered-feature-gaps.md) | SpongePowered Mixin feature map and remaining gaps |
| [docs/architecture.md](docs/architecture.md) | Crate architecture |
| [docs/build-and-cache.md](docs/build-and-cache.md) | Atomic staging and cache behavior |
| [docs/security.md](docs/security.md) | Security model and trust boundaries |
| [docs/implementation.md](docs/implementation.md) | Feasibility and measurements |
| [docs/roadmap.md](docs/roadmap.md) | Roadmap |

## License

[MIT](LICENSE)
