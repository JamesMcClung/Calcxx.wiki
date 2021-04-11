Implicit casting may or may not prove viable. Rules for implicit casting are defined by the programmer. When the interpreter comes across an object of the wrong type, but an implicit cast exists to convert the wrong type to the desired type, the interpreter applies the implicit cast.

The `cast` command is used to define rules for implicit casts. Its signature is
```
cast (rule: map<#1, #2>, guards...: list<map<#1, bool>>)
```
where `rule` is used to cast an instance `x: #1` to type `#2` provided each of the guards applied to `x` returns `true`.

## Examples

### Reals as Maps
Suppose `f: real -> real` is defined via `f(x) = 3x`. The obvious way for a human to interpret this would be as `f(x) = 3*x`. What the interpreter sees is the token `3` (a `real`) followed by the token `x` (also `real`). Normally, consecutive tokens are legal when the first token is a `map` of an appropriate type. In this case, it would be nice if `3` were actually a `map<real, real>`, since it is acting on a `real` and needs to return a `real` according to the type of `f`. This is where implicit casting kicks in. Suppose we had previously written
```java
cast r: real ~> (x: real ~> r*x)
```
This tells the interpreter that any `real` can behave as a `map<real, real>` in the specified way, which is exactly what we wanted.

### Anything as Set
When working with so-called "multi-valued functions", an operation like `4^(1/2)` should really return `{-2, 2}`. Suppose we wanted to find `4^(1/2) + 2`. Obviously `2` is a `real`, not a `set<real>`, and it may be that `set<T>` only defines addition as acting on pairs of sets.
```java
cast a: ~> {a}

4^(1/2) + 2 // returns {0, 4}
```

### Using Guards
Sometimes, a set might collapse to a singleton after an operation is applied. A simple example would be `(2^.5)^2`, which we might like to yield `2` and not `{2}`.
```java
extractElement: map<iset<#>, #> // we specifically only allow iterable sets
extractElement(s) = s.take(1)

isSingleton: map<iset<#>, bool>
isSingleton(s) = s.size() == 1

cast(extractElement, isSingleton)

1 + (2^.5)^2 // returns 3, since the singleton is cast to its element
(2^.5)^2 + 1 // returns {3}, assuming 1 can be cast to a set like above
```

Here, `cast` is taking two arguments: `extractElement` and `isSingleton`. The first argument of `cast` is always the map used to perform the implicit cast. Any subsequent arguments are predicates, called _guards_, that are used to determine whether the cast can be performed. It would make no sense to cast, say, `{1, 2}` to a `real`. Without the guard `isSingleton`, such a cast could occur, but could arbitrarily return either `1` or `2`.

### Chain Casts
A single token can be cast multiple times until it reaches an acceptable type:
```java
isComplex = q:quaternion ~> q.imj == q.imk == 0
toComplex = q:quaternion ~> complex(q.re, q.imi)

isReal = z:complex ~> z.im == 0
toReal = z:complex ~> z.re

cast(toComplex, isComplex)
cast(toReal, isReal)

sqrt(quaternion(4,0,0,0)) // returns 2
```

Here, we have `sqrt: real -> real` operating on a quaternion. First, the interpreter checks what types a `quaternion` can be cast to, and finds `toComplex`. From there, it checks what `complex` can be cast to, and finds `toReal`. This is the goal, so it gets to work. It verifies that the given quaternion passes the guard `isComplex`, and that the subsequent `complex` passes the guard `isReal`. 
