---
title: Wasm Interface Type (WIT)
---
> The WIT (Wasm Interface Type) language is used to define Component Model [interfaces](https://component-model.bytecodealliance.org/design/wit.html#interfaces) and [worlds](https://component-model.bytecodealliance.org/design/wit.html#worlds). WIT isn’t a general-purpose programming language and doesn’t define behaviour; it defines only _contracts_ between components.

## Exports
Add a `wit/wit.world`:
```wit
package docs:adder@0.1.0;

interface add {
    add: func(x: u32, y: u32) -> u32;
}

world adder {
    export add;
}
```

Source code `src/lib.rs`:
```rust
mod bindings {
    //! This module contains generated code for implementing
    //! the `adder` world in `wit/world.wit`.
    //!
    //! The `path` option is actually not required,
    //! as by default `wit_bindgen::generate` will look
    //! for a top-level `wit` directory and use the files
    //! (and interfaces/worlds) there-in.

    // The line below will be expanded as Rust code containing
    wit_bindgen::generate!({
        path: "wit/adder/world.wit",
    });

    // In the lines below we use the generated `export!()` macro reuse and
    use super::AdderComponent;
    export!(AdderComponent);
}

/// Struct off of which the implementation will hang
///
/// The name of this struct is not significant.
struct AdderComponent;

impl bindings::exports::docs::adder::add::Guest for AdderComponent {
    fn add(x: u32, y: u32) -> u32 {
        x + y
    }
}
```

With this we have exported a function, which can be imported by another component or invoked directly with wasmtime:
```bash
wasmtime run --invoke 'add(1, 2)' <path-to-wasm-file>
```

To import the function, we will need another component `calculator` and within its `world.wit` we define the following:
```wit
package docs:calculator@0.1.0;

interface calculate {
    enum op {
        add,
    }
    eval-expression: func(op: op, x: u32, y: u32) -> u32;
}

world calculator {
    export calculate;
    import docs:adder/add@0.1.0;
}

world app {
    import calculate;
}
```
With this we can use it within the calculator:
```rust
// src/lib.rs

// Generated code that includes both the import stubs for adder functionality
// and the stubs for exports is generated into the `bindings` module below
//
// Note that while wit_bindgen::generate only creates stubs for imports,
// not implementation -- this component will be built with *unsatisfied*
// (but usable) imports (e.g. the add).
mod bindings {
    use super::Component;
    wit_bindgen::generate!({
        generate_all
    });
    export!(Component);
}

/// The struct from which all implementation will hang
struct Component;

// Implementation of the `docs:calculator/calculate` export
impl bindings::exports::docs::calculator::calculate::Guest for Component {
    fn eval_expression(expr: String) -> u32 {
        // TODO: Cleverly parse `expr` into values and operations, and evaluate them meticulously.
        bindings::docs::calculator::add::add(123, 456)
    }
}

```

**But:**
This won't work just yet, since the interface remains unsatisfied after build. Right now we told it that there's an `add` function *somewhere*, but we don't provide the implementation essentially. What we need to do is [[02-Software-Engineering/Technology/WebAssembly/Component-Composition|Component Composition]].