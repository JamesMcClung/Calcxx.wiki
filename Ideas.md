This is a collection of unpolished ideas that I would like in Calcxx.

# Types

- `namespace` as a type

## Implicit Casting Definition Syntax

```java
mymap: map<t1, t2>
mymap = ...

// no guards:
cast t1 -> t2 via mymap

// with guards:
mycondition: map<t1, bool>
mycondition = ...
cast t1 -> t2 via mymap if mycondition
```
where `cast`, `via`, and `if` are keywords, and `t1` and `t2` are types.

## Maps

"void maps" that take no argument, and have the following implicit casting rule:
```
cast map<void, #> -> # via f ~> f() // just evaluates f
```


# Symbols
Basically reflection, but cursed.
Symbols are implemented as 
```java
class Symbol<T> {
    val = None :: T
    def = : 
}
