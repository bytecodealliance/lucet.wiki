# Compiling on Linux

Support for WebAssembly was introduced in LLVM 8, released in March 2019.

As a result, Lucet can be compiled with an existing LLVM installation, provided
that it is up to date.

We successfully compiled it on macOS, Arch Linux and Ubuntu 19.04 using standard
system packages.

## Compilation on Ubuntu 19.04

On recent Ubuntu versions, the `cmake`, `clang` and `lld` packages must be
installed:

```sh
apt install curl ca-certificates clang lld
```

You will need to install `wasi-sdk` as well. Note, you may need to run `dpkg`
with elevated privileges to install the package.

```sh
RUN curl -sS -L -O https://github.com/CraneStation/wasi-sdk/releases/download/wasi-sdk-7/wasi-sdk_7.0_amd64.deb \
    && dpkg -i wasi-sdk_7.0_amd64.deb && rm -f wasi-sdk_7.0_amd64.deb
```

In order to compile applications to WebAssembly, builtins need to be installed
as well:

```sh
curl -sL https://github.com/CraneStation/wasi-sdk/releases/download/wasi-sdk-6/libclang_rt.builtins-wasm32-wasi-6.0.tar.gz | \
sudo tar x -zf - -C /usr/lib/llvm-8/lib/clang/8.0.0
```

Install the latest stable version of the Rust compiler:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

Enter the Lucet git repository clone, and fetch/update the submodules:

```sh
cd lucet

git submodule update --init
```

Finally, compile the toolchain:

```sh
cargo build --release
```