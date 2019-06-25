# End-to-end integrity and authentication of Lucet assets

Lucet tools have the ability to verify digital signatures of their input, and produce signed output, ensuring continuous trust even if assets have to transit over unsecured networks.

* `lucetc` can be configured to only compile source code (`.wasm`, `.wat` files) if a signature is present, and can be verified using a pre-configured public key.
* Shared libraries produced by the `lucetc` compiler can themselves embed a signature, computed using the same secret key as the source code, or a different key.
* The `lucet-wasi` runtime can accept to run native code only if it embeds a valid signature for a pre-configured public key.

Secret keys can be protected by a password for interactive use, or be password-less for automation.

[Minisign](https://jedisct1.github.io/minisign/) is the signature system used in Lucet through the [minisign crate](https://crates.io/crates/minisign); key pairs and signatures are fully compatible with other implementations.

