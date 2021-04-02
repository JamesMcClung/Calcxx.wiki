# Overview

Each object has a "type" describing what it is. For example, the type of `3.14` could be `real`, i.e. a real number. Types are used to enforce the compatibility of different objects in an expression.

## Built-in Types

- `real`: real numbers
- `complex`: complex numbers
- `quaternion`: quaternion numbers
- `set<type>`: sets containing elements of the specified type
- `map<type1, type2>`: maps with a domain of `type1` and codomain of `type2`
- `matrix<dim1, ..., dimN; type>`: matrices with the specified dimensions and elements of the specified type
- `tuple<type1, ..., typeN>`: tuples where each element is of the specified type
- `symbol<type>`?

## Parametrized Types

Some types can be parametrized using `<>`. For example, in `set<domain>`, `domain` is itself a type. Thus `set<real>` and `set<complex>` are distinct types: the former contains sets of real numbers, while the latter contains sets of complex numbers. In general, it is impossible to have a `set` that contains elements from disjoint domains.

Types can be parametrized by non-types as well. For example, `matrix<3; R>` is a valid type.

# Subtypes

Some types may qualify as other types. A `real` is also a `complex`, and a `complex` is a `quaternion`. Other user-defined types may have similar relations.

In Calcxx, subtyping "distributes" across type parametrization. Non-type parameters must be equal for a parametrized type to be a subtype of anoter type. So for example, `matrix<2, 2; real>` is a subtype of `matrix<2, 2; complex>` but not of `matrix<3, 3; real>`.

