# Differences Between Codebases

##  The spectrum of "useful for not Cubix" vs. "only exists to support Cubix"

Here is a vague proto-policy for how to make the decision of "Should I specialize this codebase in ways that make it less useful for non-Cubix applicatiions?" (As of 4/21/20.)

compdata is basically a separate codebase, theoretically useful outside Cubix. It already does some of this special-casing, and may continue to do so.

comptrans is basically part of Cubix, and is described in the Cubix paper. Its purpose is modular decomposition of existing language definitions, i.e.: it can only be used for Cubix-like things.. While maintaining some modularity, we can make decisions specifically to make it support Cubix.

compstrat is in-between. It's an interesting artifact in its own right, and hypothetically useful for other users of compdata.

## On support for old GHC

Cubix (and codebases designed explicitly to support it) does not need to support old GHC. Perhaps when we have more users, we'll need to stay backward-compatible with old GHC, but, right now, we don't.

# On GHC Extensions

### `TypeApplications` vs. `Proxy` for Passing Type Parameters

The question of whether to allow regular use of `AllowAmbiguousTypes` is still undecided. The main argument against: Sreenidhi claims to have encountered a situation where `AllowAmbiguousTypes` caused a defect that would not be caught by the compiler. Concrete examples would be welcome, to help determine if examples exist that would not be eliminated by other restrictions on use.

For any function meant to be part of the external interface of a logical module (grouping of files), so that ease of use is a substantial consideration, if it can be given a signature using `TypeApplications` without requiring `AllowAmbiguousTypes`, then do so.

# On information hiding

One of Haskell's great flaws is that it lacks a real module system.

If you want to hide a data declaration, and guarantee that you can change the constructors without breaking any importing module, then you have options.

But if you're doing lots of higher-kinded programming as we are and need to hide a type synonym, then you don't have this option.

And if you want to hide a predicative property, like "<x> is represented by trees of a certain shape," (or see the string sanitization example in ["You are a Program Synthesizer"](http://www.pathsensitive.com/2018/12/my-strange-loop-talk-you-are-program.html)), then it's down to discipline.

### Hidden representations

`compdata` has several kind synonyms, e.g.:

    type Sort = *
    type Signature = [(Sort->*)->(Sort->*)]
    type Term :: Signature -> Sort -> *

Treat these opaquely. Also treat type constructors such as `Term :: Signature -> Sort -> *` opaquely. This means that importing modules may freely operate on signatures and terms, but would not be allowed to write `HFix (Sum fs)`. (the raw tree representation) and use the fact that this is equivalent to `Term fs`. Use these kind signatures and do not drop down to raw kinds like `* -> *`.

The switch to kind synonyms was made recently (Dec 2020) when we realized it was possible, and it's possible there is still code that relies on the definitions of these kinds. Haskell does not provide support expunging the codebase of such uses.

### Regions of the codebase

`Cubix.Language.Parametric.*`, except `Cubix.Language.Parametric.Syntax`, is core framework code. So is `Cubix.Language.Info`.

`Cubix.Language.Parametric.Syntax` and the specific language folders are normal framework code.

`Cubix.Transformations` is user code that just happens to be shipped with Cubix.


Only core framework code may know about the raw representation of terms. `HFix` and `Sum` should not be appearing outside these modules (and should still be used sparingly within those modules). 