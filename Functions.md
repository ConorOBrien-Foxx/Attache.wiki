Functions in Attache live in the global scope. An in-progress collection of the functions available in Attache can be found [here](https://conorobrien-foxx.github.io/Attache/).

## Function overwriting

If, for whatever reason, you wish to extend the functionality of a function, you can do something similar to the following:

```
old_print .= Print
Print[] := old_print["Printing:", ...__]

Print[1, 2, 3]
?? Print: 1 2 3
```

A bit fancier, and without having to declare a new variable:

```
Print := { _["Printing:", ...__2] }&:Print
Print[1, 2, 3]
```