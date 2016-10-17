The `d` operator creates a function. It is used in conjunction with the `ed` and `ru` operators.
The `ed` operator stops writing to the code of a function.
The `ru` operator runs a function.

The arguments of the function go from A to Z; there can only be 26 or else `ru` will crash.

Category: **COMPLEX**

Syntax:
```
d <String|NAME> <Number|ARITY>
ed
ru <String|NAME> <|ARG_A> <|ARG_B> ... <|ARG_Z>
```

Example:
```
> $ The arity is the number of arguments of the function.
> d \myFunction 2
. + A B
. ed
> ru \myFunction 3 4
7
```