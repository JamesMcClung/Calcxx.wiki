A symbol has to be declared either [[explicitly|#Explicit_Declaration]] or [[implicitly|#Implicit_Declaration]] before a value can be assigned to it.

# Explicit Declaration

Before a symbol is defined, it can be declared:
```
symbol: type
```

For example, the following code declares `norm` to be a map from the quaternions to the reals before defining it:
```
norm: map<quaternion, real>
norm(q) = sqrt(q*q')
```

Note that here (assuming `sqrt` is of type `map<real, real>`), `q*q'` is [[implicitly cast|Types#Implicit_Casting]] to be `real`. 

# Implicit Declaration

It is sometimes not necessary to explicitly declare a symbol. In these cases, the type is inferred from context.

For example,
```
a = 3           // real
z = 1 + i       // complex
q = i + 4j      // quaternion
A = [1, 2]      // tensor<2; real>
f(x) = 2*x + a  // map<real, real>
g(x) = 2*x + z  // map<complex, complex>
s = {f, g}      // set<map<complex, complex>>
```

`set<real> subset set<complex>`
`map<real, real> subset map<complex, complex>`

```
x: real
f: map<real, real>; f(a) = a
S: set<map<real, complex>>
S = {f}

S = S union {}

```
<!-- TODO -->