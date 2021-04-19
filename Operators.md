Calcxx supports operator overloading and some perhaps bizarre infix functionality. "Special" characters can be used in identifiers, but cannot be adjacent to "non-special" characters. For example, `+-` is a valid name (of, say, a `map<(real, real), set<real>>`) but `+3` is not. Note that the underscore `_` is both special and non-special; it can thus be used as a bridge, enabling names such as `+_3`.

#### Special Characters
`+`, `-`, `*`, `/`, `~`, `%`, `:`, `=`, `<`, `>`, `|`, `&`, `^`, `!`, `?`, `$`, `_`

<!-- I will have to change how comments are done... maybe ## or $ -->
<!-- how will _ work?-->
<!-- should : be reserved?-->

#### Non-Special Characters
Roman letters, Greek letters, digits, `_`

Some identifiers are reserved and cannot be redefined.
#### Reserved Tokens
| Token     | Usage         |
| :-------: | :------------ |
| `=`       | assignment    |
| `:`       | declaration   |
| `::`      | explicit cast |
| `->`      | map declaration   |
| `~>`      | map definition|

Some characters do not appear on either of the above lists. They cannot be used in identifiers at all.
#### Reserved Characters
| Symbol    | Usage         |
| :-------: | :------------ |
| `.`       | various       |
| `#`       | wildcards     |
| `@`       | annotation    |
| `;`       | delimiter     |
| `,`       | delimiter     |
| `(`, `)`  | grouping, tuples  |
| `[`, `]`  | indexing, lists   |
| `{`, `}`  | blocks, sets  |


# Operator Overloading
```java
class integer {
    const val: real

    @static @infix @nary @precedence(20)
    def + : integer... -> integer
    +(ns) = integer({sum = 0; for n in ns: sum += n.val; sum}) // using standard map definition

    @infix @precedence(20)
    def - : (_, integer) -> integer // `_` refers to `integer` (the type of `this`, which is implicitly passed in the _ position)
    this - y = integer(this.val - y.val)

    @prefix @precedence(20)
    def - : _ -> integer
    -this = integer(-this.val)

    @postfix @precedence(50)
    def ! : _ -> integer
    this! = 1 if this.val == 0 else (x-1)! // using implicit casting
}
cast (n: integer ~> n.val)
cast (x: real ~> integer(x)) (x: real ~> x == floor(x))

n = 1 :: integer
m = 2 :: integer

n! + -m         // -1
n + n + m + m!  // equivalent to integer.+(n, n, m, m!)

```

## Annotations
Annotations can be applied to methods to change how they behave.

#### Annotations
| Annotation    | Description   |
| :-----------: | :------------ |
| `postfix`     | Placed after argument |
| `prefix`      | Placed before argument |
| `infix`       | Placed between arguments |
| `nary`        | Arguments passed as a list (requires `@infix`)|
| `nary(n)`     | Arguments passed as a tuple (requires `@infix`)|
| `static`      | Alternative to prefixing static members with `.`?|
|`precedence(n)`| Specifies precedence of operator. Higher precedences bind more tightly; ties are settled left-right.|



```java
@postfix
! : nat -> nat
n! = 0 if n==0 else (n-1)!

@infix
to: int * int -> seq<int>
m to n = for i = m; i < n; i++: i
```