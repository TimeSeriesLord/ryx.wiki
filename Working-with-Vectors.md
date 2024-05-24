# Working with Vectors

Vectorized operations (aka Vectorization) applies mathematical operators to vectors. Thus, what you can do with true scalars, you can do with true vectors. The RLI will apply an operation to each element of a vector. 


```
 » b: 0 .. 6
ʳʸˣ»  [0 1 2 3 4 5 6]
 » b < 4
ʳʸˣ»  [true true true true false false false]
 » b <= 4
ʳʸˣ»  [true true true true true false false]

» v: vector 0  .. 6
ʳʸˣ»  make vector! [0 1 2 3 4 5 6]

 » v <= 4
ʳʸˣ»  [true true true true true false false]
```



 