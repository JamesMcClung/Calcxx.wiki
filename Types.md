Each object has a "type" describing what it is. For example, the type of `3.14` could be `real`, i.e. a real number. Types are used to regulate the compatibility of different objects in an expression.

# Built-in Types

- `real`: real numbers
- `complex`: complex numbers
- `quaternion`: quaternion numbers
- `list<type>`: a variable-length array of the specified type
- `set<type>`: sets containing elements of the specified type
- `map<type1, type2>`: maps with a domain of `type1` and codomain of `type2`
- `tensor<dim1, ..., dimN; type>`: tensors with the specified dimensions and elements of the specified type
- `tuple<type1, ..., typeN>`: tuples where each element is of the specified type
- `symbol<type>`: used to define constants like pi

# Parametrized Types

Some types can be parametrized using `<>`. For example, in `set<domain>`, `domain` is itself a type. Thus `set<real>` and `set<complex>` are distinct types: the former contains sets of real numbers, while the latter contains sets of complex numbers. In general, it is impossible to have a `set` that contains elements from disjoint domains.

Types can be parametrized by non-types as well. For example, `tensor<3; R>` is a valid type.

# Subtypes and Supertypes

Some types may qualify as other types. A `real` is a `complex`, and a `complex` is in turn a `quaternion`. Other user-defined types (see [[classes]]) may have similar relations.

In Calcxx, subtyping can "distribute" across type parametrization. If type `foo<bar>` describes a type 
<!-- TODO -->
Non-type parameters must be equal for a parametrized type to be a subtype of anoter type. So for example, `tensor<2, 2; real>` is a subtype of `tensor<2, 2; complex>` but not of `tensor<3, 3; real>`. However, `map<^complex, real>` is __not__ a subtype of `map<quaternion, real>`! This is indicated by the caret `^` in the definition of `map`, meaning that the reverse ordering is to be used: `map<complex>, real>` is a subtype of `map<real, real>`.


# Implicit Casting

While all elements of a subtype are elements of the supertype, _some_ elements of a supertype may be elements of the subtype. It is possible to add rules to implicitly cast a supertype element to a subtype element. If an implicit casting fails, an error is thrown.

## Built-in Implicit Casting Rules

| Type | Target Type | Rule |
| ----- | ----- | ----- |
| `complex` | `real` | `real(z) = \re(z) if \im(z) == 0`
| `quaternion` | `complex` | `complex(q) = \re(q) + \i\imi(q) if \imj(q) == 0 and \imk(q)==0`
| `quaternion` | `real` | `real(q) = \re(q) if \imi(q) == 0 and \imj(q) == 0 and \imk(q) == 0`
| `set<#>`  | `#` | `#(s) = s[0] if \size(s) == 1`
| `#`       | `set<#>` | `set<#>(x) = {x}`
| `#`       | `map<#, #>` | `map<#, #>(x)(y) = x*y`
| `#t`       | `map<tensor<#dims; #t>, tensor<#dims, #t>` | `map<tensor<#dims; #t>, tensor<#dims, #t>(x)(A) = x*A`
| `tensor<#dims; #t>` | `map<#t, tensor<#dims; #t>>` | `map<#t, tensor<#dims; #t>>(A)(x) = A*x`

### Example

```
s: real
A: tensor<3; real>
s A
A s
```

In the third line, `s` is implicitly being used as a map acting on `A`. Following the mathematical convention of implicit multiplication, `s` is interpreted as a `map<tensor<3; real>, tensor<3; real>>`.

In the fourth line, the reverse happens, and an analagous rule for implicit casting kicks in.

# Wild Types

Types that use wildcards (`#`) are called _wild types_. Many examples come from matrix math, such as the transpose:

```
transpose: map<tensor<#dims; #type>, tensor<cycle(#dims, 1); #type>>
transpose(A) = ...
```

# Custom Types
