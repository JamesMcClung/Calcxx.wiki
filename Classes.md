A class is a [[type|Types]] with customizable properties.

# Defining a Class

Consider the following example and demonstration of a class:
```
class vector {
    x: real
    y: real

    dot: map<vector, real>
    dot(v) = x*v.x + y*v.y

    .polar: map<tuple<real, real>, vector>
    .polar(r, theta) = vector(r*cos(theta), r*sin(theta))
}

// let's try it out!
u = vector(1, 2)
v = vector.polar(1, \pi) // equivalent to v = vector(-1, 0)
u.dot(v) // returns -1
```

## Fields

A class usually contains one or more _instance fields_, each of which may or may not be defined. In `vector`, there are three instance fields: `x`, `y`, and `dot`. An instance field is accessible via an instance of the class, such as `u` or `v` in the example above. Note that `dot` is defined, whereas `x` and `y` are merely declared. Undeclared instance fields are automatically built into the constructor, as explained below.

We also have one _static field_, `.polar`, which is a field of the class itself. As the definition of `v` demonstrates, static fields are accessed via the class itself.

Fields are accessed by the `.` operation. An instance of a class, and the class itself, has its own namespace. So while all `vector`s are guaranteed to have the fields `x`, `y`, and `dot`, it is possible to artificially insert more fields into an instance:

```
u.z = 3
v.z // error
u.z // 3
```
Note the use of [[implicit declaration|Declarations#Implicit_Declaration]] when defining `u.z`.

## The Constructor

A class only has one constructor, which is generated automatically and shares the class name. (What really happens is that the class `vector` is interpreted as a special `map<tuple<real, real>, vector>` that instantiates and initializes an instance of `vector`.)

The constructor accommodates for an undefined instance field by including it as an argument, in order of declaration. Defined instance fields and static fields are ignored by the constructor.

Static fields can be used as 'alternative' constructors, as `.polar` exemplifies.

# Subtypes

Building off of the `vector` example above, let's define a new class `unitVector`:

```
class unitVector :sub vector {
    theta: real // a unit vector in two dimensions is characterized entirely by its argument

    x: map<void, real> // redeclare x and y to be voidmaps
    y: map<void, real>

    x() = cos(theta)
    y() = sin(theta)
}

u = vector(2, 3)
yhat = unitVector(pi/2)
yhat.dot(u) // 3
```

The `:sub vector` indicates that `unitVector` is a [[subtype|Types#Subtypes_and_Supertypes]] of `vector`. All the code within the `vector` class is inserted at the start of `unitVector`. However, a unit vector cannot have arbitrary components, so we use a trick: overwrite the previous `x` and `y` with void maps, which are evaluated as if they were reals. Now, the only undefined field is `theta`, so the constructor for `unitVector` only has that as its argument.
<!-- TODO explain void maps -->

A class can be a subtype of multiple other classes, as in `class foo sub: bar, baz { ...`. This is the same as with subtyping one class, where the code of each superclass is inserted in order from left to right.

# Supertypes

Unlike in most other languages, classes can explicitly be _supertypes_ of other classes. Further continuing the vector example, we might have
```java
class vector3 :super vector {
    z: real
    default z = 0
    
    dot = v: vector3 ~> v.x * x + v.y * y + v.z * z :: real // dot is now map<vector3, real>
}

u = vector(1, 3)
w = vector3(-1, 1, 5)
u.dot(w) // error, unless we provide an implicit cast from vector3 to vector, which is bad
w.dot(u) // 2
(u :: vector3).dot(w) // we expect this to be valid, but error
```

solution: supertyping is done by safe implicit casting?
