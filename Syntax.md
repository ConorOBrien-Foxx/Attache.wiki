## Basics

```
?? this is a single line comment

Print["Hello, World!"]            ?? this outputs something

(* and this is a multiline comment
   it spans multiple lines *)

Print[3 + 5]                      ?? 8
Print[Double[4]]                  ?? 8
Print[3 = 4]                      ?? false

?? global variable declaration
i := 0
Print[i]                          ?? 0
i := i + 5
Print[i]                          ?? 5
If[i % 2 = 0,
  Print["i is even"],
  Print["i is odd"]
]
?? i is odd

username := Chomp[ReadLine[]]
Print[$"Hello, ${username}!"]
```

## Variables

There are two types of variables in Attache:

 - Global
 - Local

Global variables are always accessible. Local variables are scope-dependent.

```
i := 10
scoped := {
     i .= 3
     Print["Inside scoped:", i]
}
Print[i]
scoped[]
Print[i]

(*
Output:
  10
  Inside scoped: 3
  10
*)
```

[Try it online!](https://tio.run/##SywpSUzOSP3/P1PBylbB0ICrODm/IDUFxKnmUgCBTAU9WwVjCDugKDOvJFrJM684MyVVAaLUSklHITOWq5YLIglkQsSjY@Ei//8DAA "Attache – Try It Online")

## Arrays and Hashes

Arrays can be made in a variety of ways. The first way is to use the `V` command (short for "Vector"). This `V` can be omitted for equivalent functionality. For example:

```
Print[ V[1, 2, 3] ]
?? equivalently:
Print[ [1, 2, 3] ]
```

Alternatively, you can use the tie operator (`'`) to create arrays:

```
Print[1'2'3]
```

Hashes are created using `<~ ... ~>`. For example:

```
julia := <~
     age -> 12,
     name -> "julia"
~>
```

This creates a hash with keys `"age"` and `"name"`.

## Curried functions

Simple curried functions can be created in two different ways. First, one can use the functional operators `&` and `&:` to bind arguments to a function. The following equivalences hold:

```
(f&x)[...args]     is the same as     (x&:f)[...args]     is the same as      f[...args, x]
(x&f)[...args]     is the same as     (f&:x)[...args]     is the same as      f[x, ...args]
```

One can use `<~` and `~>` to denote arguments. For example:

```
add3 := Add<~3~>
Print[add3[4]]     ?? 7
```

This is ideal for functions with many parameters.