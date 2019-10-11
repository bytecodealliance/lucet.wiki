# Example usage of the `lucet-runtime` crate.

The following Rust code loads a WebAssembly module compiled using `lucetc` and calls its `main()` function.

## `.cargo/config`:

This presence of that file is important in order to have symbols from the runtime properly exported.

```toml
[build]
rustflags = ["-C", "link-args=-rdynamic"]
```

## `Cargo.toml`:

```toml
[package]
name = "lucet-example"
version = "0.1.0"
edition = "2018"

[dependencies]
lucet-runtime = "0"
wasi-common-lucet = "0"
```

## `src/main.c`:

```rust
use lucet_runtime::*;
use wasi_common_lucet::WasiCtxBuilder;

fn main() {
    wasi_common_lucet::export_wasi_funcs();
    let dl_module = DlModule::load("example.so").unwrap();
    let region = MmapRegion::create(1, &Limits::default()).unwrap();
    let mut instance = region.new_instance(dl_module).unwrap();
    let wasi_ctx = WasiCtxBuilder::new()
        .and_then(|x| x.inherit_stdio())
        .and_then(|x| x.build())
        .unwrap();
    instance.insert_embed_ctx(wasi_ctx);
    instance.run("main", &[]).unwrap();
}
```