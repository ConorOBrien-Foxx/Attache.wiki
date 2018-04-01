Currying is an interesting feature of Attache, in that it is seamlessly integrated with its syntax. A function is _curried_ when you can pass separate arguments to the function with successive invocations. Whereas normal function invocation looks like this:

```
Print["Hello", "World!"]
```

A curried function could be invoked like this, for an equivalent meaning:

```
PrintCurried["Hello"]["World"]
```

In Attache, to begin this currying style, one simply uses `<~` and `~>` instead of `[` and `]` to call a function. For example:

```
print_curry := Print<~_1, _2~>
```

And, invocation:

```
print_curry["Hello"]["World"]
?? prints "Hello World"
```

It's just that simple! To decompose this, each abstract `_1` and `_2` refer to the `N`th curried argument passed. So, `_1` is the first argument passed (`"Hello"`), and _2 is the second argument passed (`"World"`). One is not limited to using the arguments in order:

```
Print<~_2, _1~>["Hello"]["World"]
?? prints "World Hello"
```