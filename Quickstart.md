This document gives a brief overview of the syntax and the type system of LM.

## Primitive types
Built in types are `Int`, `Bool`, `String`, `Float` and `Char`, `Unit`.
By convention, types names always start with uppercase.

## Variable declarations
You can add a variable declaration at top level of a file, or inside a block.
```rust
let a = 2;
// big numbers can have _ separators for readability
let b = 200_000_000;
let f = 23.5;

let bool1: Bool = true;
let bool2: Bool = false;
let u: Unit = unit;

// standard escaping rules for strings using \
let s = "asdf";

// you can interpolate arbitrary expressions inside
// strings by using ${...} syntax.
let s1 = "asdf ${a}"

// you can add type annotations to let declarations
let x: Int = 4;
```

## Blocks
You can put a block anywhere an expression is expected.
A block can contain declarations and expressions separated by semicolons.
```rust
let x = {
  let y = 10;
  let z = 34;
  y + z;
}
```

A block returns the last expression of its body.

## Functions
Function expressions (or lambdas) are defined using the `fn` keyword.

```rust
let addOne = fn(a: Int) => a + 1;

// functions can be called by following any expression with (<args>)
let two = addOne(1);
// functions can have multiple parameters and and optional return type
// annotation.
// Type annotations are necessary for function parameters where
// they can't be inferred from immediate context.
let sum = fn (a: Int, b: Int): Int => a + b;

// function parameters are labeled, so you can pass them
// out of order when calling them.

let z = sum(b = 23, a = 3);
```

```rust
// Types for functions are written using `fn` keyword too.
let sum: fn(a: Int, b: Int) => Int = fn (a, b) => a + b;
// For label less function,
let sum: fn(Int, Int) => Int = fn(a, b) => a + b;
// since this definition doesn't have labels in its type,
// it can't be called using labels.

// Note that because when the compiler reaches the right hand
// side of an assignment with type annotation, the type of the
// RHS is already known. This means we can skip parameter annotations
// in RHS

```

## Generics
```rust
// Functions can take generic params, which are wrapped with []. (instead
// of <> like you may be more familiar. This is to simplify the parser)

let id = fn[T](a: T) => a;

let boolVal = id(true); // inferred as Bool
let intVal = id(3); // inferred as Int

// In type syntax, generics are represented using [] => Type syntax.
let id: [T] => fn(T) => T =
  fn(a) => a;
```

Functions defined using `let` declarations can only be used after their
declaration. For declaring recursive functions, you can use `fn` declarations.

```rust
fn fib(x: Int) =>
  // since if is an expression, we can skip braces around
  // the body
  if (x <= 1)
    1
  else
    fib(x - 1) + fib(x - 2);
```