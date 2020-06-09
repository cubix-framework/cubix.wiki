Cubix, compstrat, and comptrans use a modified version of the Snap style rules: http://snapframework.com/docs/style-guide . The primary difference is that the cap on line lengths is removed.

The style guideline of cubix-compdata is "Try to make your code blend in with what is already there."

These differences exist because cubix-compdata is a fork of an existing project.

## GHC Extensions

Place `{-# LANGUAGE #-}` pragmas at the top of the file on their own line. Alphabetize all GHC extensions.

## Naming

### Policies

Unicode names are prohibited.

### Cubix/Compdata Common names and abbreviations

`h` prefix / `H` prefix/suffix (e.g.: `htraverse`, `HTraversable`, `caseH`): Higher-order functor. Refers to operations that work on type constructors of kind `(*->*)->(*->*)`. Used in compdata to distinguish terms that operate over multi-sorted terms, signatures represented by higher-order functors, vs. ones for single-sorted terms, which use type functions of kind `*->*`.

`Cxt`: "Context." In programming languages, refers to a term with a hole (look up "reduction semantics"). Confusingly, also refers to the set of type assumptions and typeclass constraints when typechecking a term, or, in Haskell, the explicitly-written typeclass constraints of a function. (Jimmy's note: I personally hate this abbreviation, and prefer "ctx," but it's frequently used in the literature, and in compdata.)

`c`: "Constraint." Used for type constructors which return a constraint kind.

`f`,`g`: "Functor." `g` used when there are multiple.

`l`: "Label." Frequently used in Cubix for the sort of a term.

`i`: "Index." Frequently used in compdata for the sort of a term.

Suffix `L` (e.g.: `ExpL`): "Label." Used in Cubix for the type associated with a sort.

Prefix `K` (e.g.: `KExtractF`, `KDynCase`): A reference to the K combinator in combinatory logic. An instance of `KFoo f` implies an instance of `Foo (HFix f)`. **Jimmy picked up this naming convention from compdata and really liked it, but is having trouble reconstructing the reasons why it's so fitting.**

Prefix `i`:  Short for "inject," used for smart constructors. From the original Data Types à la Carte paper.

### Compstrat naming conventions

This naming scheme was taken from the [KURE](https://hackage.haskell.org/package/kure-0.2) library.

Suffix `R` (e.g.: `anybuR`): Rewrite; means the function is type-preserving (rewrites a term to another term of the same sort).

Suffix `T` (e.g.: `onetdT`): Translate; means the function rewrites a tree to a fixed type.

`td` (e.g.: `crushtdT`): Top-down traversal

`bu` (e.g.: `anybuR`): Bottom-up traversal