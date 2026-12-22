# Benchmark

Time of `lincheck.check` on register histories of 1,000 to 64,000 calls, from one
client and from ten overlapping ones. Half of the histories end in a read that no
order explains. The program fails on a wrong verdict.

The dependency path expects this directory and the library as sibling members of
one workspace. From a new directory `WS` beside this checkout:

```sh
mkdir WS && cp -r CHECKOUT WS/verify && mv WS/verify/bench WS/bench
echo 'pkg_v1.Workspace(members: ["verify", "bench"])' > WS/hirsel.hdata
cd WS/bench && hirsel build . --release --grant Clock --grant Stdout -o ../run && ../run
```
