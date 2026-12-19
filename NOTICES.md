# Notices

The model explorer and consistency history are ports of Hirsel's
[standard library](https://github.com/hirsel-lang/hirsel/tree/9cd311c651e49711b2a8805e1dc45cb7be7cc645/core/std).
The generator combinators, integer and scalar conversions and linearizability
search also draw on its prop and sim/lincheck implementations.

MIT License

Copyright (c) 2026 Samuel Galanakis

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Linearizability

The Wing–Gong search with Lowe's memoization follows
[Porcupine](https://github.com/anishathalye/porcupine/tree/97cd067defd99df172053ba7f4ca5bbae57fe446).
The register and zero-duration laws adapt its test histories.

The MIT License (MIT)
=====================

**Copyright (c) Anish Athalye (me@anishathalye.com)**

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
of the Software, and to permit persons to whom the Software is furnished to do
so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Property testing

Algorithm references for the independent Hirsel implementation include

- [Hedgehog](https://github.com/hedgehogqa/haskell-hedgehog/tree/3928c308b88edf724fa73d6098d5027cb33e8d2a/hedgehog), Jacob Stanley, BSD-3-Clause. Integrated generation and shrinking, integer origins and structural deletions.
- [QuickCheck](https://github.com/nick8325/quickcheck/tree/3d8fe8686024760006ca1ca656cbdd82cd71f11e), Koen Claessen, Björn Bringert and Nick Smallbone, BSD-3-Clause. List chunk removal and element shrinking.
- [splitmix](https://github.com/haskellari/splitmix/tree/66ca2edbe935582cb66fd1fd36d1cd06366d9779), Oleg Grenrus, BSD-3-Clause. The generator here uses the fixed golden increment and Stafford Mix13 as in [Sebastiano Vigna's public-domain SplitMix64](https://prng.di.unimi.it/splitmix64.c). Child streams use a single mixed word as a fresh seed.
