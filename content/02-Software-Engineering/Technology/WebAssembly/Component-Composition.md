---
title: Component Composition
---
> When you compose components, you wire up the imports of one _primary_ component to the exports of one or more other _dependency_ components, creating a new component. The new component, like the original components, is a `.wasm` file, and its interface is defined as follows:
> 
> - The new component _exports_ the same exports as the primary component.
> - The new component _does not export_ the exports of the dependency components.
> - The new component _imports_ all the imports of the dependency components.
> - The new component _imports_ any imports of the primary component that the dependencies didn’t satisfy.
> - If several components import the same interface, the new component imports that interface—it doesn’t “remember” that the import was declared in several different places.

## Usage
For the example in [[02-Software-Engineering/Technology/WebAssembly/WebAssembly-Interface-Type|WIT]]:
```bash
wac plug calculator.wasm --plug adder.wasm -o composed.wasm
```
 But its actually possible to plug multiple components (interfaces):
 ```bash
 wac plug path/to/component.wasm --plug path/to/dep1.wasm --plug path/to/dep2.wasm -o composed.wasm
 ```
 