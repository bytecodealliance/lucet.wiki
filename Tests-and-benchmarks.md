# Tests and benchmarks

Most of the crates in this repository have some form of unit tests. In addition,
`lucet-runtime/lucet-runtime-tests` defines a number of integration tests for
the runtime, and `lucet-wasi` has a number of integration tests using WASI C
programs.

We also created the `sightglass` benchmarking tool to measure the runtime of C code
compiled through a standard native toolchain against the Lucet toolchain. It
is provided as a submodule at `/sightglass`.

Sightglass ships with a set of microbenchmarks called `shootout`. The scripts
to build the shootout tests with native and various versions of the Lucet
toolchain are in `/benchmarks/shootout`.

Furthermore, there is a suite of benchmarks of various Lucet runtime functions,
such as instance creation and teardown, in `/benchmarks/lucet-benchmarks`.