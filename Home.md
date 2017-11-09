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
   3. Which fields are mutable.

The monad is needed when we construct values with a mutable constructor.

The state thread is needed when we pattern match with such a constructor:
a mutable field of type `a` is matched as a value of type `Ref s a`,
where `s` is the state thread.

Note that in some cases `s` may not appear anywhere in the resulting type
(e.g. `T4`), in which case it is essentially **existentially** quantified.

Another wrinke is that in some cases (e.g. `T1`) the state thread appears nowhere
in the type but it can be computed from the type.

We could capture these details using a type class like `PrimMonad`:

    class Monad m => PrimMonad m where
      type PrimState m
      primitive :: (State# (PrimState m) -> (# State (PrimState m), a #)) -> m a


Mutable Wrappers
----------------

Using the class we can generate a *wrapper* for a mutable constructor as follows:

    wrapC xs = primitive (\s -> (# s, C xs #))

Here the inner `C` corresponds to a use of the ordinary "pure" constructor, which is not exposed directly to programmers.  If there were strictness annotations, the wrapper should take care of those too, as usual.

Note that this means that if the mutability will be happening in monad `m`, then we need a dictionary for `PrimMonad m`.  See "Checking Constructors" below for further discussion.


Type Checking Patterns
----------------------

When pattern matching with a mutable constructor, `C ps` where `C` is a mutable constructor and `ps` are nested patterns:

  1. Lookup the type of the constructor, which will look something like `forall as bs. ts -> m T` 
  2. Instantiate the `as` with unification variables, and `bs` with existentials,
     which would result in `ts'`, `m'`, and `T'`.
  3. The input of the pattern (e.g., the scrutinee of a `case`) should be of type `T'`
  4. The patterns `ps` should be inspecting values of type:
      * `t'` for an ordinary non-mutable field, or
      * `Ref (PrimState m') t'` for a mutable field

Checking Constructors
---------------------

Consider the following example:

    data T :: (* -> *) -> * where
      C :: mutbale Int -> m (T m)
 
It is interesting in that `m` is not fixed, but rather it is a parameter to `T`.   As we mentioned previously,
to construct values with `C` we need a `PrimMonad` constraint.  Therefore the type for `C` should be:

    C :: PrimMonad m => Int -> m (T m)

We have at least two options:
   1. Add a `PrimMonad` constraint implicitly
   2. Requires that programmers write the constraint explicitly.

While 2) is more explicit, it has the undesirable side effect that the dictionary for `PrimMonad` will
be stored with the constructor, which may be undesirable as it will make all objects of the type larger, and we really don't need it to be stored there.


Relevant Locations in the Typechecker
--------------------------------------

* `module TcTyClsDecls` validation of data declarations
* `tcDataConPat` in `TcPats`  type checking of constructor patters





