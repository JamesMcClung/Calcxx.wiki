# Subtyping Distribution over Parametrization

Problem with distribution:
```java
class box<T> { // basically a pointer
    x: T
}

rbox: box<real>
cbox: box<complex>
qbox: box<quaternion>

cbox = box(3i)

// problem with writing to field (if box<complex> were a subtype of box<quaternion>)
qbox = cbox
qbox.x = 4+i+j // ostensibly fine but throws error, because qbox.x is really cbox.x which is complex
q: quaternion
q = qbox.x // but this is guaranteed to be fine, since qbox.x actually yields complex values

// problem with reading a field (if box<complex> were a subtype of box<real>)
rbox = cbox
rbox.x = 5.1 // guaranteed to be fine, since rbox.x actually permits complex values
r: real
r = rbox.x // but now this throws errror
```

Versus what is allowed in other languages:
```java
r: real
c: real

r = 4
c = r // all we do is "read" r; we can't "write" anything to r itself
```

This kinda shows why `map<domain, codomain>` is a valid subtype of `map<#1 :sub domain, #2 :super codomain>` (i.e., `#1` is any type that is a _subtype_ of `domain`, and `#2` is any type that is a _supertype_ of `codomain`). The input of a map is "write-only", and the output is "read-only".

## Possible Solution

Parameter types could be declared `read`- or `write`-only, as in e.g.
```java
class box2<read Tr, write Tw> {
    x: Tr // read-only
    y: Ty // write-only
}

rqbox: box2<real, quaternion>
ccbox: box2<complex, complex>
qrbox: box2<quaternion, real>

ccbox = box2(1+i, 1-i)
rqbox = ccbox           // error because rqbox.x is readable and should be a real but yields a complex, and ALSO
                        // because rqbox.y is writable so rqbox.y = i+j should be safe, but isn't because it only permits complex values

qrbox = ccbox           // this is fine: qrbox.x, when read, will yield a complex, which is a valid quaternion
                        // and qrbox.y, when written, permits any complex and thus any real
```

This demonstrates that `box2<Tr, Tw>` is a valid subtype of `box2<#1 :super Tr, #2 :sub Tw>`. Within `box2` itself, we ignore the `read`- and `write`-only constraint.