# Calculator

An interactive expression evaluator written in Java using a JavaCC-generated parser. It supports arithmetic expressions, operator precedence, and named variables — all evaluated from a REPL loop.

## Features

- Basic arithmetic: `+`, `-`, `*`, `/`
- Correct operator precedence (multiplication and division before addition and subtraction)
- Parenthesised expressions
- Variable assignment and reuse across expressions
- Division-by-zero detection
- Undefined variable detection
- Single-line REPL — type an expression and get an instant result

## How it works

The grammar is defined in `Calculator.jj` (JavaCC format). JavaCC compiles it into a recursive-descent parser. Each line entered in the REPL is parsed independently while a shared symbol table (`HashMap<String, Double>`) persists variable values across lines.

Grammar structure (lowest to highest precedence):

```
Statement  ->  Assignment | Expression
Assignment ->  IDENTIFIER "=" Expression
Expression ->  Term ( ("+" | "-") Term )*
Term       ->  Factor ( ("*" | "/") Factor )*
Factor     ->  NUMBER | IDENTIFIER | "(" Expression ")"
```

## Usage

**Compile:**
```
javac *.java
```

**Run:**
```
java Calculator
```

**Example session:**
```
Enter expressions (type 'exit' to quit):
> 2 + 3 * 4
Result: 14.0
> x = 10
Result: 10.0
> y = x / 4
Result: 2.5
> (x + y) * 2
Result: 25.0
> exit
Goodbye!
```

## Regenerating the parser from the grammar

If you modify `Calculator.jj`, regenerate the Java source files with:

```
java -jar javacc.jar Calculator.jj
javac *.java
```

Download JavaCC from https://javacc.github.io/javacc/

## Files

| File | Description |
|------|-------------|
| `Calculator.jj` | JavaCC grammar — the authoritative source |
| `Calculator.java` | Generated parser with embedded evaluation logic |
| `CalculatorConstants.java` | Generated token constants |
| `CalculatorTokenManager.java` | Generated token manager (lexer) |
| `ParseException.java` | Generated parse exception class |
| `SimpleCharStream.java` | Generated character stream handler |
| `Token.java` | Generated token class |
| `TokenMgrError.java` | Generated lexer error class |
