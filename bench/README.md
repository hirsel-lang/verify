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

On one core of an Intel Core i9-13900, in milliseconds for the whole history:

| Calls | One client | One client, refused | Ten clients | Ten clients, refused |
|---:|---:|---:|---:|---:|
| 1,000 | 0.14 | 0.44 | 6.7 | 36 |
| 4,000 | 0.50 | 1.7 | 32 | 160 |
| 16,000 | 2.2 | 7.2 | 135 | 652 |
| 64,000 | 9.0 | 27 | 551 | 2,958 |
