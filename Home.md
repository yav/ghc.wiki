This wiki contains notes about the implementation of the `Mutable Records` branch.

# Parser

  1. Add extension `MutableFields`
  2. Add the `mutable` keyword, treated as a keyword only when `MutableFields` is enabled
  3. The implementation is similar to strictness annotations (!), and results in a new construct `HsMutableTy` in `hsSyn`
  4. When `MutableFields` is enabled, `mutable` is always a keyword in types, and cannot be used as a type variable.  We may be able to work around this, but it is a bit tricky and it is not clear that it is worth, or desirable.  For example, the type signature of a GADT constructor looks just any other type signature, so it would be a bit odd if `mutable` was treated one way there, and another way in another place.
  5. `HsMutableTy` is (should be) eliminated in the type-checker (probably in `TcTyClsDecls`) when we check constructors.

# Plan for the Type-Checker

Examples:

    data T1 where
       C1 :: mutable Int -> IO T1

    data T2 s where
       C2 :: mutable Int -> ST s T2

    data T3 a where
       C3 :: mutable Int -> ST s (T3 [s])

    data T4 where
       C4 :: mutable Int -> ST s T4

The examples show various things we may have to deal with.
The important part is that a mutable data constructor needs
to know:
   1. the monad in which it operates
   2. the state-thread type

When we pattern match with such a constructor, we generate values
of type `Ref s`.  So we need a way to compute the type for `s` out
of the (instantiated) type of the constructor.

Observation: `s` will always be either a constant (e.g. `RealWorld` in the case
of `IO` as in `T1`) or one of the quantified variables in the type
of the constructor.   Note that in the last example, `T4`, `s` is
actually existentially quantified even though it does not appear
in the type of any of the fields directly---the reason is that
it appears in the types of the mutable fields when matching.

So, in the constructor we just need to remember if `s` is fixed,
or the index of the variable (be it universal or existential) corresponding
to `s`, and so when we check a pattern match, the constructor will
get instantiated as usual, and we'll simply access the resulted instantiated
type (i.e., either a unification variable, or a skolem one if `s` happened to be existential)






