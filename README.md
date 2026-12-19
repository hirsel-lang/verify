# Hirsel verification and simulation

There is no standalone `hirsel.ai/verify` package. These operations are part of
the Hirsel toolchain's `std@1` library.

| Task | Entry point | Contract |
| --- | --- | --- |
| Check that refusal at each admission preserves the expected outcome | `std.refuse.sweep` | [Refusal sweeps](https://github.com/hirsel-lang/hirsel/blob/main/core/std/api/refuse.md) |
| Cut a simulated node's links and cancel its tasks | `std.sim.node.crash` | [Simulated nodes](https://github.com/hirsel-lang/hirsel/blob/main/core/std/api/sim/node.md) |
| Render codec values in diagnostic messages | `std.show.text`, `std.show.push` | [Diagnostic display](https://github.com/hirsel-lang/hirsel/blob/main/core/std/api/show.md) |

Use the toolchain dependency in your package manifest.

```hirsel
dependencies: [("std", Toolchain(package: "std", major: 1, authority: []))],
```
