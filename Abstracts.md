Abstracts are simply a series of underscores (`_`) followed optionally by numbers (`\d+`). They are most often used to refer to a lambda's arguments. For example, `{ _1 + _2 }` means "add the first and second arguments". A single `_` without numbers is implicitly equivalent to `_1`. So, the previous example could be written as `{ _ + _2 }`.

Two underscores (`__`) refer to _all_ abstracts in order. So, if there are 4 abstracts, then `__ == [_1, _2, _3, _4]`. Moreover, `__N` refers to all abstracts after and including `_N`. So, `__3 == [_3, _4]` in the previous example.

For example:

```
pivot := { _1 + __2 }
Print[pivot[1, 2, 3, 4]]
?? [3, 4, 5]

average := { Sum[__] / #__ }
Print[average[1, 2, 4, 8]]
?? 3.75
```