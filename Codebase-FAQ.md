## Why are there default instances with weird constraints like `instance (NotSum f) => KDynCase f a`, or the definition of `KExtractF` in terms of `KExtractF'` (as of 4/21/20)?

When using OverlappingInstances, default instances are very dangerous. A typo or a quirk of the compiler may cause typeclass resolution to use the default instance instead of whatever you expected it to use. Then, whatever code you wrote will still compile, but it will generate the wrong code. Perhaps the instance you're expecting it to use does some fancy check, while the default instance is `return false`. This can be very hard to debug.

In these specific examples:

1. `KDynCase` is defined by recursion over sums. The `NotSum` constraint on the default `KDynCase` instance prevents the default instance from being used except in the base case.

2. The `KExtractF` / `KExtractF'` split prevents the default case from being used on type functions other than the few where `ExtractF` is explicitly defined, primarily `[]` and `Maybe`. Otherwise, you might put an `extractF` call in the wrong place, and it will happily compile with type `State s (MJavaTerm l) -> MJavaTerm (State s l)` or such nonsense (implementation: runtime error). The default case of `KExtractF'` itself has a `NotSum` guard, for the same reason as `KDynCase`.

This became very useful during our upgrade from GHC 7.6 to GHC 8.8. Some change in GHC caused GHC's instance resolution to see a call to `dyncase` and attempt to resolve using the aforementioned `KDynCase f a` default instance, rather than a `KDynCase` instance defined in the context. We got a compile error during the GHC upgrade. If it wasn't for this, we would have completed the upgrade but later seen bugs (oh, and we had no tests other than end-to-end tests at that time).

See https://stackoverflow.com/questions/47171805/adding-an-unused-instance-fixes-a-type-error for some explanation of GHC's quirks in picking default instances.