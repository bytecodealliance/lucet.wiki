# lucet-wasi

`lucet-wasi` is a crate providing runtime support for the [WebAssembly System
Interface (WASI)](https://wasi.dev).  It can be used as a library to support
WASI in another application, or as an executable, `lucet-wasi`, to execute WASI
programs compiled through `lucetc`.

Example WASI programs are in the [`examples`](examples) directory.

## Example

```sh
lucet-wasi example.so --dir .:. --max-heap-size 2GiB -- example_arg
```

## Usage

```text
    lucet-wasi [OPTIONS] <lucet_module> [--] [guest_args]...

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
        --entrypoint <entrypoint>                         Entrypoint to run within the WASI module [default: _start]
        --heap-address-space <heap_address_space_size>
            Maximum heap address space size (must be a multiple of 4 KiB, and >= `max-heap-size`) [default: 8 GiB]

        --max-heap-size <heap_memory_size>
            Maximum heap size (must be a multiple of 4 KiB) [default: 4 GiB]

        --dir <preopen_dirs>...                           A directory to provide to the WASI guest
        --stack-size <stack_size>
            Maximum stack size (must be a multiple of 4 KiB) [default: 8 MiB]


ARGS:
    <lucet_module>     Path to the `lucetc`-compiled WASI module
    <guest_args>...    Arguments to the WASI `main` function
```

## Preopened files and directories

By default, WASI doesn't allow any access to the filesystem. Files and directories must be explicitly whitelisted.

Instead of directly accessing the filesystem using paths, an instance will use inherited descriptors from pre-opened files.

This means that even the current directory cannot be accessed by a WebAssembly instance, unless this has been allowed with:

```text
--dir .:.
```

This maps the current directory `.` as seen by the WebAssembly module to `.` as seen on the host.

Multiple `--dir <wasm path>:<host path>` arguments can be used in order to allow the instance to access more paths.

Along with a preopened file/directory, WASI stores a set of capabilities. Lucet currently sets all the capabilities.
In particular, once a directory has been preopened, its content as well as files from any of its subdirectories can be accessed as well.

## Maximum heap size

`--heap-address-space` controls the maximum allowed heap size.

Usually, this should match the `--reserved-size` value given to `lucetc`.

## Supported syscalls

We support the entire [WASI API](https://github.com/CraneStation/wasmtime/blob/master/docs/WASI-api.md),
with the exception of socket-related syscalls. These will be added when
network access is standardized.

## Thread safety

Lucet guests are currently single-threaded only. The WASI embedding assumes
this, and so the syscall implementations are not thread-safe. This is not a
fundamental limitation, should Lucet support multi-threaded guests in the
future.

## TODOs

### Introduce optional abstraction between system clocks and WASI clocks

The current implementations of `__wasi_clock_*` delegate to the host system's
`clock_getres` and `clock_gettime`. For untrusted code, it would be useful to
limit the precision of these clocks to reduce the potential impact of side
channels. Furthermore, the `CLOCK_*_CPUTIME_ID` clocks currently give timings
for the host process, but a measure of the guest instance runtime would be
more accurate.

### Rewrite the code that implements capability checking

Much of this code is a direct port of the [`wasmtime` C implementation](https://github.com/CraneStation/wasmtime/tree/master/wasmtime-wasi/sandboxed-system-primitives),
and as such contains a fair amount of unsafety and low-level operations on
bytestrings and bitfields. Since this code is critical to the integrity of the
sandboxing model, we intend to rewrite this code in higher-level Rust that is
easier to test and verify.

## Third-Party Code

`src/wasm32.rs` is copied from
[wasmtime](https://github.com/CraneStation/wasmtime/blob/master/wasmtime-wasi/src/wasm32.rs),
along with the associated `LICENSE.wasmtime` file.

Parts of our syscall implementations are derived from the C implementations in
`cloudabi-utils`. See `LICENSE.cloudabi-utils` for license information.
