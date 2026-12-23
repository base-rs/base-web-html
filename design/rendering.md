# HTML Rendering

## Requirement

The engine must support generating HTML from Rust values, with performance and reliable agent-authored changes as primary design goals. Dynamic text and quoted attribute values must be escaped by default. Emitting trusted, unescaped markup must require an explicit operation.

A CI check counts the user-space instructions of the benchmark suite's timed operations, the static page, the component list, escaping, and the HTTP body, each under the engine and under the handwritten reference, at a pull request and at the commit it merges into, and fails where the geometric mean over a stage's workloads under either grows by more than 1%, unless the pull request states why (*Validation*).

Template source, including string literals and every Rust expression in a template, is trusted application code; interpolated values are untrusted. Escaping protects HTML text and double-quoted attribute values only. Callers are responsible for validating URLs and the values of attributes that browsers or client-side frameworks evaluate as code, and for serving documents with a declared UTF-8 encoding, without which control characters that escaping passes through could be interpreted as another encoding's escape sequences.

## Rationale

The user requested a Rust HTML template engine similar in spirit to XRB, optimized for agents and performance, and permits templates in ordinary `.rs` files. Safe defaults and compiler feedback reduce the number of mistakes an agent must detect manually.

On 23 December 2026 the user adopted base-markdown's gate on instructions for this repository, with its policy: 1%, waived only by a stated reason. Instruction counts, unlike times, are deterministic on one host, for the same paths and the same toolchain, so hosted CI can hold the two trees of one run to about 1%, as it can hold times to nothing. A trial before it counted the same tree identically at both trees, and flagged every planted regression that cost a stage more than 1%.

## Scope

The public template syntax, async-first rendering API, compiler diagnostics, and template composition. The implementation uses a compile-time Rust DSL as an experiment, not as a requirement to exclude other frontends. Additional asynchronous contracts are described in [Streaming](streaming.md).

## Validation

Exercise escaped text, quoted attributes, explicit trusted markup, nested components, Rust control flow, and propagation of output errors through public integration tests. Test that a cancelled or failed template leaves its writer refusing further output. Compile-fail tests must demonstrate diagnostics for malformed template syntax and prohibited interpolation contexts. Inspect generated code to confirm that the rendering path does not require a runtime template parser, DOM, or intermediate component strings.

Use the `render` benchmark to measure repeated rendering of a user list into a reused buffer against a handwritten writer implementation under the same release build. Record environment and measurements when making performance claims.

The gate on instructions is `cargo bake benchmark:instructions --base REV`, which the `Instructions` workflow runs on each pull request against its first parent, and again when its description is edited; it is not yet a required check. The workspace declares it in `[workspace.metadata.base-benchmark.instructions]`, in `Cargo.toml`: callgrind counts `stage_measured`, the timed loop of [`benchmarks/rendering`](../benchmarks/rendering/readme.md), and everything it calls, for 100 operations after 10 of warmup, with the same toolchain at both trees.

- **Stages:** `static`, the static page; `list`, 32 rows of 64 bytes of text; `escape`, 4 KiB of text; and `http`, the list as a pull body.
- **Presets:** `engine` and `reference`, each gated alone. The reference shares the writer and escaper, so the two tell the template's generated code apart from the writer's.
- **Workloads:** the `plain`, `escaped`, and `unicode` corpora for `list` and `escape`; for `http`, chunks of 1 KiB and 64 bytes with a consumer that yields once a frame, and 8 KiB chunks consumed at once. They are listed in `benchmarks/rendering/instructions.json`, which the gate copies.

Both trees run the working tree's benchmark package, which is the driver, but for a base that cannot build it, which runs its own. A stage under either preset whose geometric mean over its workloads grows by more than 1%, and a change to the driver, fail unless a line of the pull request's description, outside fenced code and HTML comments, starts with `Instructions:`, gives a reason of three words or more, and names each stage that grew, as `list`, and `driver` for a change to the driver. A reason covers only what it names. A stage that counts nothing fails regardless. The job's summary shows each stage's counts and its change either way.

The gate cannot see:

- small per-call costs: a branch is about two instructions, under 1% of a 450-instruction static render;
- costs under 1% that pass one pull request at a time, since each is gated against the commit before it;
- a cost that one corpus of three bears below about 3%, which the geometric mean dilutes to a third;
- anything outside `stage_measured`, such as setup and preflight;
- the kernel's work, system calls and page faults, and the hardware's, cache misses and branch prediction, which can make a change slower without an instruction more;
- contention and waiting.

Allocation is counted, since `malloc` and `free` run in user space, and memory layout moves counts: the length of the driver's arguments, which moves where its allocations fall, and the host's CPU, which glibc chooses its routines by, both change them. So counts compare only within one run, which builds and counts both trees on one host with paths of the same length; counts from different runs, or from a local run and CI, are not comparable. A small source change can also move counts by a few tenths of a percent either way, as the compiler inlines differently. Times have no agreed threshold and agent success no target; neither is an acceptance criterion yet.
