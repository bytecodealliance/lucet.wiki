`lucet-idl` is a Rust executable that implements code generation via an
Interface Description Language (IDL).  The generated code provides zero-copy
accessor and constructor functions for datatypes that have the same
representation in both the WebAssembly guest program and the host program.

Functionality is incomplete at the time of writing, and not yet integrated with
other parts of the project.  Rust code generator, definition of import and
export function interfaces, and opaque type definitions are planned for the
near future.