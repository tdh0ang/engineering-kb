---
title: Overview
---
## What it is

> [WebAssembly](https://webassembly.org/) (abbreviated _Wasm_) is a binary instruction format for a stack-based virtual machine. Wasm is designed as a portable compilation target for programming languages, enabling deployment on the web for client and server applications.

## Usage Overview

![[wasm.webp]]
A prerequisite is a compiler for the respective language since Wasm is a binary instruction format, so we need to translate first. Wasm emerged as an improvement over Javascript, though there are more and more uses for other domains, such as embedded systems for instance. 

A runtime is also required, for embedded its usually [[02-Software-Engineering/Runtime-Environments/Wasmtime|Wasmtime]], Wasmer, WasmEdge, etc. They will be able to run the `.wasm` file created by the compiler. 

## Why WebAssembly
Some architecture principles:
- **Security:** Runs in a sandbox, isolated from host (isolation being crucial for [[04-Systems-Engineering/Standards/DO-178C|certification]])
- **Performance:** Execution speed is close to native performance
- **Portability:** Independent from platform/arch (as long as runtime is present)
For a Wasm component to access the host, it has to be specified in the [[02-Software-Engineering/Technology/WebAssembly/WebAssembly-Interface-Type|WIT]] explicitly or else it reports it or fails silently.

## Wasm Module vs Component
**Wasm Modules** are the simplest form of wasm binaries, with some drawbacks such as only being able to use integer or floating point as args or return. A string would need to pass an adress offset as well as the string length for instance. Furthermore, data representation differ from languages and a module needs to import/export memory for it to work.

This is why **Wasm Components** exist, which solve the complexity that would come with core modules. And on top of that we get [[02-Software-Engineering/Technology/WebAssembly/WebAssembly-System-Interface|WASI]] with components, enabling host interaction. 

## Example
Several languages have a compiler for Wasm, though I find Rust to be quite solid and also fairly easy as well. 

Example code: 
```rust
// Template for WebAssembly Components

mod bindings {
    wit_bindgen::generate!(
        {
            world: "component-template",
            path: "wit",
            generate_all,
        }
    );
    export!(Template);
    use super::Template;
}

use crate::bindings::exports::wasi::cli::run::Guest;

struct Template;

impl Guest for Template {
    fn run() -> Result<(), ()> {
        println!("Hello, Wasm");
        Ok(())
    }
}
```

Build with:
```bash
cargo build --target wasm32-wasip2 --release
```

For running it see [[02-Software-Engineering/Runtime-Environments/Wasmtime|Wasmtime]]. 

