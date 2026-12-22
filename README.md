# Hirsel Verify

`hirsel.ai/verify@1` checks properties, state machines and concurrent histories.
It uses only toolchain `std@1`. Both the library and its tests run with empty
grants. A seed and the same deterministic callbacks reproduce a failing case.

Add the Git package with `hirsel add github:hirsel-lang/verify@<commit> --as verify`.
The [packed consumer](examples/consumer/main.hirsel) exercises all five modules.

## Find a small counterexample

```hirsel
fn threshold(n: u64) -> Result[(), String] {
    if n >= 10 {
        return Error("at least ten")
    }
    Ok(())
}

@test
fn find_boundary() -> Result[(), String] {
    let cfg = verify.prop.Config(seed: 0, cases: 100, max_shrinks: 300)
    let g = verify.prop.u64_in(0, 1000)
    let Failed(_, _, _, 10, _, _) = verify.prop.check(cfg, g, threshold) else {
        return Error("missed boundary")
    }
    Ok(())
}
```

`prop.check` returns `Passed(cases)` or
`Failed(seed, case_index, original, shrunk, shrink_steps, message)`.
The index starts at zero. Each trial, including a rejected shrink, counts
towards `max_shrinks`. With zero trials the original is returned unchanged.
A shrink counts only when it fails for the same cause: the message text before
its first `:`, ignoring digits and minus signs. Put varying text after a colon,
as in `"lost update: \(key)"`. The message comes from the last accepted failure.
Return `Error` to report a counterexample. An assertion or a runtime failure aborts the check.

| Generator | Domain |
| --- | --- |
| `bool_()`, `u64_in(lo, hi)`, `i64_in(lo, hi)` | Boolean or inclusive integer interval, including full-width ranges |
| `ascii(min, max)`, `utf8(min, max)` | Printable ASCII or arbitrary Unicode scalars, lengths in scalars |
| `bytes_of(min, max)`, `list_of(g, min, max)` | Byte strings and lists with inclusive length bounds |
| `option_of(g)`, `one_of([(weight, g), …])` | Optional values or weighted alternatives. The total must fit a positive u64 |
| `just(value)`, `pair(a, b)`, `map(g, f)` | Constants, products and transformations |

Generation records the choices that produced the input. Shrinking deletes
chunks of whole elements, then reduces individual choices towards zero or the
nearest range endpoint. A weighted choice keeps its selected generator.
Transformations run again on every candidate. A result is locally minimal
under these moves when the search finishes within budget. A budget cutoff
returns the best failure found so far. Replaying a seed with `rng.seed` and
successive `prop.sample` calls visits the same unshrunk cases.

## Check concurrent calls

Create a `verify.lincheck.History[Input, Output]` with `lincheck.new()`.
Append `Call(time, process, input)` and `Return(time, process, output)` with
`lincheck.record(mut h, event)`. Both return the same zero-based call ordinal.
The recorder refuses decreasing timestamps, overlapping calls on one process
and unmatched returns without changing the history. Equal timestamps overlap
across processes. Process order is always preserved.

`lincheck.check(h, initial, step, budget)` takes a deterministic sequential
specification `fn(State, Input) -> (State, Output)`. State and output must be
keys. A pending call may take effect after invocation or be omitted.
Wing–Gong–Lowe search tries calls before the earliest outstanding return and
memoizes exhausted pairs of call set and model state.

- `Linearizable(order)` gives call ordinals in a legal sequential order.
- `NonLinearizable(count)` identifies a failing prefix of the first `count`
  recorded events. The prefix can include pending calls and need not be shortest.
- `BudgetExceeded` is inconclusive. The budget counts candidate attempts.
  It does not bound the cost of the caller's step function.

When the number of calls open at once is bounded, each step costs the same however
long the history is. A call that never returns keeps the steps after it growing.
The [benchmark](bench/README.md) measures histories of up to 64,000 calls.

See the [register, key-value and FIFO laws](laws/lincheck_laws.hirsel).
The [exhaustive laws](laws/lincheck_oracle.hirsel) compare 20,000 short random
histories with every possible order. Another compares `model.leads_to` with
[every set of states](laws/liveness_oracle.hirsel) of 5,999 small graphs.
For versioned services, `history` separately checks session floors,
freshness, idempotent replies and recovery against modeled committed values.
Capture a request at invocation, then pass it to `history.read` on delivery.

## Test a state machine

`model.run_model(cfg, machine, commands, max_commands)` generates traces from
zero through `max_commands` and shrinks failures as lists. A
`Machine[State, System, Command, Output]` initializes both states afresh for
every trial. It checks the invariant before the first command, runs the
reference and system transitions, checks `post(command, expected, observed)`,
then checks the invariant again. Replay the returned trace with
`model.run_commands(machine, trace)`. The [model laws](laws/model_laws.hirsel)
include a counter bug that requires two commands to reproduce.

For bounded exhaustive search, `model.explore` traverses a finite transition
graph breadth first, checking safety and collecting coverage witnesses.
`ToDepth` reports a depth or state limit. `Closed` establishes closure.
Use `token` and `replay` for failures, `follow` for concrete paths,
`leads_to` for weakly fair liveness and `conforms` for observed traces.

## Random streams and authority

`rng.seed` initializes SplitMix64. `next_u64`, inclusive `next_range`,
`next_bool` and Fisher–Yates `shuffle` advance the stream in place. `split`
advances it once and seeds a child from that word. This generator is for
reproducible tests. It requires no entropy source.

Bind the package with `authority: []`. Hirsel reports **conditional** on the
consumer's audit card because generators and model callbacks carry function
values. Every reached authority set is empty. The [package specification](https://github.com/hirsel-lang/hirsel/blob/main/docs/spec/packages.md)
reserves the verdict `pure` for exports that also carry no functions.
Use deterministic, capability-free callbacks for reproducible checks.

```sh
hirsel fmt --check .
hirsel check .
hirsel test . --all --rerun
hirsel audit --frozen
```

The [packed consumer job](.github/workflows/laws.yml) runs a separate
consumer against this archive and checks its frozen audit for empty authority
and function-only carried values. See [NOTICES.md](NOTICES.md) for licenses.

## Linearizability fixtures

Porcupine at `97cd067defd99df172053ba7f4ca5bbae57fe446` supplies the
expected verdicts in `porcupine_test.go`. The 102 named Jepsen histories
contain 17,046 events. 23 are legal and 79 illegal. The input file for
etcd_095 has no test verdict and is excluded. Its [Jepsen source](https://github.com/ahorn/linearizability-checker)
is credited by the upstream test data. Indeterminate writes and swaps stay
pending. A timed-out read supplies no observation.

The six key-value histories contain 9,148 events. Each client count
(1, 10 and 50) has a legal and an illegal history. They run by independent
key, as in the upstream partitioned checker. A state that cannot prefix any
observed value stays unobservable until the next overwrite. This equivalence
keeps concurrent append permutations within the test budget. Search exhaustion
always fails. The suite also checks four set histories, two instantaneous
histories and the two register histories. Go-specific cancellation, partition
scheduling, nondeterministic model wrappers and visualization are outside the
deterministic checker API.
