## Definition
> A program that translates source code written in one programming language into another form (usually machine code, bytecode, or executable code) while keeping the program's logic intact.

Rust, C → machine code

## Compiler Workflow

```mermaid
flowchart TD
	A(Input: Source Code) --> B[Preprocessor]
	B -->|Modified Source Program| C[Compiler]
	C -->|Target Assembly Program| D[Assembler]
	D -->|Relocatable Machine Code| E[Linker]
	E --> F(Output: Target Machine Code)
```

**Preprocessor**
- Copies and includes header files (`#include`).
- Expands macros (`#define`).
- Removes comments.
- Handles conditional compilation (`#ifdef`, `#ifndef`).

**Compiler**
- Translates the preprocessed source code into assembly code.
- Checks syntax and types.
- Performs code optimizations.

**Assembler**
- Converts assembly instructions into machine code.
- Generates relocatable object files.
- Resolves local symbols and assigns addresses within sections.

**Linker**
- Combines object files and libraries.
- Resolves external references between files.
- Assigns final memory addresses.

**Target Machine Code**
- Final executable machine code.
- Ready to be loaded and executed by the target system.