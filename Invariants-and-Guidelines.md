## Before you replace a node with a generic node

You must ask: "Do the semantics of the generic node model the semantics of the language-specific node?"

All generic fragments have semantics, given in the Haddock documentation for that fragment. Tool-builders are instructed to rely on them when building multi-language tools.

Designing generic fragments is difficult, and, every time a new language is added, there's the risk that the existing fragment must be redesigned to model the new language. The generic fragment for function calls and declarations, for instance, took 3 hours just to design in thought, and it still doesn't support separate function prototypes.

Sometimes you'll want to model a feature with a generic fragment, and find it doesn't quite match. For example, the `Block` fragment assumes that it delimits a scope, which is not true of block statements in JavaScript (but is true of JavaScript function bodies). Thus, inner blocks in JavaScript are not modeled with `Block`. (This will likely need a redesign when we add support for more recent versions of JavaScript, which have separate `let`, `const`, and `var` declarations.)

Make sure to search through the language's spec for corner cases that can violate this. As a general rule, **you will learn things from working on a language that you will never learn from working in a language**. Do you know when `Foo x = null; x.foo();` doesn't throw a null-pointer exception in Java? Do you know what the `auto` keyword does in C? (It's very different from the `auto` keyword in C++11.) I (Jimmy) had no idea about either before working on Cubix.

This is harder in languages without a formal spec. For example, we made the mistake of using the generic `Assign` fragment to model Python assignments, even though generic assign assumes the RHS is evaluated before the LHS, which is not true in Python. As of 10/6/20, this is still in Cubix, and it is wrong, though none of the compiler tests exposed it. (The solution will likely be to weaken and parameterize this assumption of generic `Assign`.)
