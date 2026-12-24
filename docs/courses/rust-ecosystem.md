# Rust ecosystem: scope of each course

The scope file of Rust ecosystem: what the module names do not show. Read by `ingrain-exercises` before it writes the exercises of a Rust ecosystem module. The modules themselves are in each `course.json`; this file holds the scope (where a course stops) and the rules that follow from it. Terms: `docs/glossary.md`.

**Audience.** The reader already codes and has done Rust core. Every module teaches the crate's forms, rules and traps, never a Rust concept or a general idea.

Rules:
- An exercise uses Rust core, what the module teaches and what the modules before it taught (the catalog order, `content/prod/rust/catalog.json`)
- A line here wins over what the module name suggests
- A module with no line here covers what its name says
- When a module is renamed, moved or removed, change its line here

## Output that cannot be predicted
Exercises are never run, so every `output` must follow from reading the program.
- Random values (`rand`): show results that hold for any value (a length, a range check), or leave out `output`. A seed does not help: the values cannot be worked out by reading
- Task and thread order (`tokio`, `rayon`): await or join in a fixed order, or collect the results before printing. `for_each` with a `println!` gets no `output`
- Timestamps (`tracing`): turn the time off in the subscriber (`without_time`), or leave out `output`
- The network (`reqwest`, `tokio` TCP): no `output` that depends on a remote server
- A quiz never asks for output that can vary

## Where each course stops
| Course | Leaves to |
|---|---|
| serde | formats beyond a short look in `other-formats` |
| thiserror | `anyhow` (applications), backtrace fields (they need the nightly compiler) |
| anyhow | deriving error types (thiserror) |
| tokio | async mechanics, futures and executors (core `async`), threads and `std` channels (core `concurrency`) |
| rayon | threads, `Mutex` and atomics themselves (core `concurrency`) |
| regex | plain string methods (core `strings-and-text`) |
| rand | cryptography, other distributions of `rand_distr` |
| tracing | exporting to outside services (metrics, OpenTelemetry) |
| reqwest | servers (axum), the runtime (tokio), JSON mapping (serde) |

## Rules per module
**thiserror**
- `error-enums`, `from-attribute`: core `error-handling` built these by hand; start with a short recap, then show what the derive replaces

**anyhow**
- `adding-context`: `context` and `with_context`, and when the lazy form matters
- `printing-error-chains`: the `{}`, `{:#}` and `{:?}` formats, and walking the causes with `chain`

**tokio**
- `join-set`: with the basics of spawning, after `join-handles`
- `testing-async`: `#[tokio::test]` and paused time

**rayon**
- `par-iter`: `par_iter`, `into_par_iter` (also on ranges) and `par_iter_mut`
- `collect`: also collecting into a `Result`
- `sums-and-searches`: `sum`, `count`, `min`, `max`, `any`, `all`, `find_any` and `find_first`
- `reduce-and-fold`: the two side by side, and why the identity is a closure
- `join-scope-spawn`: `join`, `scope` and `spawn`, and what a panic does in them
- `thread-pools`: `ThreadPoolBuilder`, `install` and the global pool
- `shared-state`: atomics and `Mutex` inside parallel iterators, `map_init` and `for_each_init`
- `par-bridge`: also parallel maps and sets as a source, mentioned

**regex**
- `compile-once`: also what a search costs and why there is no backtracking

**rand**
- Open: choose the `rand` version before writing exercises, since method names differ between releases. The module names follow the newer ones (`rng`, `random_range`)
- `ranges-and-bools`: `random_range`, `random_bool`, `random_ratio`
- `choosing-items`: one item and many
- `uniform-and-standard`: the two distributions side by side
- `seeding`: also tests that stay reproducible
- `generic-over-rng`: also the core RNG trait behind `Rng`

**tracing**
- `event-macros`: opens with what `tracing` adds over `log`
- `fields`: structured fields and the `%` and `?` sigils
- `span-macros`: `span!` and its level forms, `enter` and `in_scope`
- `instrument-attribute`: `#[instrument]` and its options
- `async-spans`: instrumenting futures and spawned tasks; never `enter` across an `.await`
- `text-formats`: compact, pretty and the format options

**reqwest**
- `retry-patterns`: a small loop with `reqwest` errors, no retry crate

**clap, indicatif, ratatui, crossterm, axum, sqlx**
No modules yet.
