# Subtyping Distribution over Parametrization

In most languages, subtyping does not "distribute" over parametrization. In Java, for instance, `ArrayList<Double>` is _not_ a subclass of `ArrayList<Object>`, even though `Double` is a subclass of `Object`. The example below illustrates the two problems that could arise if subtyping distributed.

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

This shows why `map<domain, codomain>` should be a valid subtype of `map<#1 :sub domain, #2 :super codomain>` (i.e., `#1` is any type that is a _subtype_ of `domain`, and `#2` is any type that is a _supertype_ of `codomain`). The input of a map is "write-only", and the output is "read-only".

## Possible Solution

Parameter types could be declared `read`- or `write`-only, as in e.g.
```java
class box2<read Tr, write Tw> {
    x: Tr // read-only outside of this class
    y: Tw // write-only outside of this class
}

rqbox: box2<real, quaternion>
ccbox: box2<complex, complex>
qrbox: box2<quaternion, real>

r: real
q: quaternion

ccbox = box2(1+i, 1-i)
r = 1
q = i+j+k

// suppose box2<complex, complex> were a subtype of box2<real, quaternion>...
rqbox = ccbox           // this would be valid by definition

r = rqbox.x             // valid because rqbox.x is believed to be real, but ERROR because it is actually complex
// rqbox.x = r          // invalid because rqbox.x is read-only
// r = rqbox.y          // invalid because rqbox.y is write-only AND rqbox.y is believed to be a quaternion
rqbox.y = r             // valid and no error

q = rqbox.x             // valid and no error
// rqbox.x = q          // invalid because rqbox.x is read-only AND rqbox.x is believed to be real
// q = rqbox.y          // invalid because rqbox.y is write-only
rqbox.y = q             // valid because rqbox.y is beelieved to be quaternion, but ERROR because it is actually complex


// suppose box2<complex, complex> were a subtype of box2<quaternion, real>...
qrbox = ccbox           // this would be valid by definition

// r = qrbox.x          // invalid because qrbox.x is believed to be a quaternion
// qrbox.x = r          // invalid because qrbox.x is read-only
// r = qrbox.y          // invalid because qrbox.y is write-only
qrbox.y = r             // valid and no error

q = qrbox.x             // valid and no error
// qrbox.x = q          // invalid because qrbox.x is read-only, and error since qrbox.x is actually real
// q = qrbox.y          // invalid because qrbox.y is write-only, but no error was prevented
// qrbox.y = q          // invalid because qrbox.y is believed to be complex
```

This demonstrates that `box2<Tr, Tw>` is a valid subtype of precisely `box2<#1 :super Tr, #2 :sub Tw>`. Within `box2` itself, we ignore the `read`- and `write`-only constraints.

```java
class box3<read Tr, write Tw> {
    x: Tr // read-only outside of this class
    y: Tw // write-only outside of this class

    tfwr: map<Tw, Tr>
    tfrw: map<Tr, Tw>
}

ccbox = box3<complex, complex>(...)
qrbox: box3<quaternion, real>
qrbox = ccbox // should be valid, according to reasoning above
// rqbox: box3<real, quaternion> is not a valid subtype to begin with

tfrq: map<real, quaterion>          // map that permits reals, yields quaternions
tfqr: map<quaternion, real>         // map that permits quaternions, yields reals
tfrq, tfqr = ...
qrbox.tfwr                          // map that ostensibly permits reals, yields quaternions (but actually is complex -> complex)
qrbox.tfrw                          // map that ostensibly permits quaternions, yields reals (but actually is complex -> complex)

// What can we do with tfwr (real -> quaternion)?

qrbox.tfwr = tfqr                   // valid, no error
qrbox.tfwr = tfrq                   // valid, ERROR

// tfqr = qrbox.tfwr                // invalid, would error
tfrq = qrbox.tfwr                   // valid, no error

// What can we do with tfrw (quaternion -> real)?

qrbox.tfrw = tfqr                   // valid, no error
// qrbox.tfrw = tfrq                // invalid, would error

tfqr = qrbox.tfrw                   // valid, ERROR
tfrq = qrbox.tfrw                   // valid, no error
```

What are we allowed to do with `tfwr` and `tfrw`? Runtime errors only arise if we allow `tfwr` to be written, or for `tfrw` to be read. So we can safely allow `tfwr` to be _read_ and `tfrw` to be _written_.

This is regretably complicated, but it allows for maps to be polymorphic, which is crucial to my vision for this language.