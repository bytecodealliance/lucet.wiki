`lucet-wasi` is a crate providing runtime support for the [WebAssembly System
Interface (WASI)](https://wasi.dev).  It can be used as a library to support
WASI in another application, or as an executable, `lucet-wasi`, to execute WASI
programs compiled through `lucetc`.

See ["Your first Lucet application"](#your-first-lucet-application) for an
example that builds a C program and executes it with `lucet-wasi`.

For details on WASI's implementation, see
[`lucet-wasi/README.md`](lucet-wasi/README.md).