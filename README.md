# MicroJava Compiler (MJCompiler)

An academic compiler implementation for the **MicroJava** programming language. The project covers the main stages of compilation, from tokenization and parsing to semantic checking and bytecode generation.

## Tech stack

- **Java** — semantic analysis, code generation, and compiler integration
- **JFlex** — lexical analyzer generation
- **Java CUP** — parser generation and abstract syntax tree construction
- **MicroJava runtime** — execution and disassembly of generated object code
- **Apache Ant / Eclipse** — build workflow and development environment

## Compiler pipeline

```text
MicroJava source
      |
      v
Lexical analysis (JFlex)
      |
      v
Syntax analysis (CUP)
      |
      v
Abstract syntax tree (AST)
      |
      v
Semantic analysis
      |
      v
Code generation
      |
      v
MicroJava object code
```

## Main components

- **Lexer specification:** `spec/mjlexer.flex`
- **Parser specifications:** `spec/mjparser.cup` and `spec/mjparser_astbuild.cup`
- **Semantic analysis:** `src/rs/ac/bg/etf/pp1/SemAnalyzer.java`
- **Code generation:** `src/rs/ac/bg/etf/pp1/CodeGenerator.java`
- **Compiler entry point:** `test/rs/ac/bg/etf/pp1/Compiler.java`
- **Generated code:** Java lexer/parser and AST classes under `src/rs/ac/bg/etf/pp1/`
- **Build automation:** `build.xml`

## Build and run

### Prerequisites

- JDK compatible with the included academic compiler tools
- Apache Ant or Eclipse with Java support
- Required JARs referenced in `.classpath` and `build.xml`, including JFlex, CUP, Log4j, symbol table, and MicroJava runtime libraries

> Some dependencies may be course-provided. Ensure the referenced `lib/` files are present before building.

From the `MJCompiler` directory:

```bash
ant compile
```

The Ant build regenerates lexer/parser sources and compiles the Java sources. **Important:** the `delete` target in `build.xml` removes generated source files; review it before running to avoid losing local modifications.

For a prepared object file (`test/program.obj`), the build includes commands to disassemble and execute it:

```bash
ant disasm
ant runObj
```

The `runObj` target depends on a debug run. These commands require the runtime JAR and a valid compiled object file at the expected path. Compilation of a MicroJava source file is driven by the provided `Compiler` entry point, and can also be configured through Eclipse.

## What I learned

This project covers language grammars, tokenization, AST traversal, symbol/type checking, compile-time error reporting, and instruction generation. It demonstrates a deeper understanding of how source code is translated into executable instructions.

## Notes

The archive includes generated Java AST/parser files and Eclipse workspace/build artifacts. For a clean public repository, keep source specifications and meaningful source code, exclude IDE caches and build outputs, and document any course-specific runtime dependencies.
