This wiki contains notes about the implementation of the `Mutable Records` branch.

# Parser

  1. Add extensions `MutableFields`
  2. Add the `mutable` keyword, treated as a keyword only when `MutableFields` is enabled
  3. The implementation is similar to strictness annotations (1), and results in a new construct `HsMutableTy` in `hsSyn`
  4. When `MutableFields` is enabled, `mutable` is always a keyword in types, and cannot be used a type variable.
     We may be able to work around this, but it is a bit tricky and it is not clear that it is worth, or desirable.  For example, the type signature of a GADT constructor looks just any other type signature, so it would be a bit odd if `mutable` was treated one way there, and another way in another place.