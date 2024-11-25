# For Developers

This page provides technical documentation for developers who want to understand or contribute to Tidal's codebase.

## Architecture Overview

Tidal is implemented in Rust and follows a traditional compiler/interpreter architecture:

1. **Lexer** (`lexer.rs`): Converts source code into tokens
2. **Parser** (`parser.rs`): Converts tokens into an Abstract Syntax Tree (AST)
3. **Interpreter** (`interpreter.rs`): Executes the AST

## Core Components

### Lexer
- Defined in `lexer.rs`
- Implements token recognition for language constructs
- Key token types include:
  - Keywords (`var`, `novar`, `print`, etc.)
  - Operators (`+`, `-`, `*`, `/`, etc.)
  - Literals (numbers, strings, booleans)
  - Identifiers
  - Delimiters

### Parser
- Defined in `parser.rs`
- Creates AST nodes from token stream
- Implements operator precedence and grammar rules
- Maintains scope information
- Key structures:
  - `ASTNode` enum: Represents all possible syntax constructs
  - `Value` enum: Represents runtime values
  - `Parser` struct: Main parsing logic

### Interpreter
- Defined in `interpreter.rs`
- Executes AST nodes
- Manages variable environment
- Handles function calls and library imports
- Implements type checking and runtime error handling

## Error Handling

Errors are centralized in `error.rs` with the `Error` enum covering:
- Syntax errors
- Type errors
- Runtime errors
- IO errors
- Library-related errors

## Build Tidal

- For Windows: `cargo build --release`
- For Unix: `cargo build --release --features unix`