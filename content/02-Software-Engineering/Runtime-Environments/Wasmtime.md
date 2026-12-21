---
title: Wasmtime
---
## Overview

> A fast and secure runtime for WebAssembly
> -- [Wasmtime](https://wasmtime.dev/)

## Architecture

![[wasmruntime_arch.png]]

Somewhat comparable to [[02-Software-Engineering/Runtime-Environments/Java-Virtual-Machine|JVM]], Wasmtime enables running `.wasm` binaries on any system which has the runtime installed. The runtime handles the binary and things like system calls.
## Features
As stated on their webpage:
- Fast
- Secure
- Configurable
- [[02-Software-Engineering/Technology/WebAssembly/WebAssembly-System-Interface|WASI]]
- Standards Compliant

## Usage 
Running a compiled component:
```bash
wasmtime run target/wasm32-wasip2/release/wasm_component_template.wasm
```

There are many more details that can be found via:
```bash
wasmtime --help
```

For instance, it is possible to invoke a specific function:
```bash
wasmtime run --invoke 'add(1, 2)' <path-to-wasm-file>
```

Though this will need some fancy doing with [[WebAssembly-Interface-Type#Exports|exports]].