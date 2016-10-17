The `d` operator creates a function. It is used in conjunction with the `ed` and `r` operators.
The `ed` operator stops writing to the code of a function.
The `r` operator runs a function.

The arguments of the function go from A to Z; there can only be 26 or else `r` will crash.

Category: **COMPLEX**

Syntax:
```
d <String|NAME> <Number|ARITY>
ed
r <String|NAME> <|ARG_A> <|ARG_B> ... <|ARG_Z>
```

Example:
```
> $ The arity is the number of arguments of the function.
> d \myFunction 2
. + A B
. ed
> r \myFunction 3 4
7
```