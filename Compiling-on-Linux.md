# Compiling on Linux

Support for WebAssembly was introduced in LLVM 8, released in March 2019.

As a result, Lucet can be compiled with an existing LLVM installation, provided
that it is up to date.

We successfully compiled it on macOS, Arch Linux and Ubuntu 19.04 using standard
system packages.

#### Compilation on Ubuntu 19.04

On recent Ubuntu versions, the `cmake`, `clang` and `lld` packages must be
installed:

```sh
apt install curl ca-certificates clang lld

update-alternatives --install /usr/bin/wasm-ld wasm-ld /usr/bin/wasm-ld-8 100
```

In order to compile applications to WebAssembly, builtins need to be installed
as well:

```sh
curl -sL https://github.com/CraneStation/wasi-sdk/releases/download/wasi-sdk-5/libclang_rt.builtins-wasm32-wasi-5.0.tar.gz | \
sudo tar x -zf - -C /usr/lib/llvm-8/lib/clang/8.0.0
```

Install the latest stable version of the Rust compiler:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

Fetch, compile and install the WASI sysroot:

```sh
git clone --recursive https://github.com/CraneStation/wasi-sysroot

cd wasi-sysroot

sudo make WASM_CC=clang-8 WASM_NM=llvm-nm-8 WASM_AR=llvm-ar-8 \
  INSTALL_DIR=/opt/wasi-sysroot install

cd - && sudo rm -fr wasi-sysroot
```

Enter the Lucet git repository clone, and fetch/update the submodules:

```sh
cd lucet

git submodule update --init
```

Set relevant environment variables:

```sh
export WASI_SYSROOT=/opt/wasi-sysroot
export CLANG_ROOT=/usr/lib/llvm-8/lib/clang/8.0.0
export CLANG=clang-8
```

Finally, compile the toolchain:

```sh
cargo build --release
```