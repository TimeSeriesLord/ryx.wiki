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


 » v
ʳʸˣ»  make vector! [10 9 8 7 6 5 4 3 2 1 0]
 » v + 2
ʳʸˣ»  make vector! [12 11 10 9 8 7 6 5 4 3 2]

» v: vector 10 .. 0
ʳʸˣ»  make vector! [10 9 8 7 6 5 4 3 2 1 0]
 » v * 12
ʳʸˣ»  make vector! [120 108 96 84 72 60 48 36 24 12 0]
 » v / 6
ʳʸˣ»  make vector! [20 18 16 14 12 10 8 6 4 2 0]
```

Now if you were to divide that vector again, you will not get the answer that you might expect. The RLI will toss away the remainders since a vector! consists of 
scalars of the same datatype!

```
 » v / 6
ʳʸˣ»  make vector! [3 3 2 2 2 1 1 1 0 0 0]
 » 
```

To achieve the desired outcome, first coerce the vector! into a block! and then 

```
 » map.2 :divide to-block v 6
ʳʸˣ»  [3.3333333333333335 3 2.6666666666666665 2.3333333333333335 2 1.6666666666666667 1...
```

or

```
 » v: 10 .. 0
ʳʸˣ»  [10 9 8 7 6 5 4 3 2 1 0]

 » v: vec v
ʳʸˣ»  make vector! [10 9 8 7 6 5 4 3 2 1 0]
 » v * 12
ʳʸˣ»  make vector! [120 108 96 84 72 60 48 36 24 12 0]
 » v / 6
ʳʸˣ»  make vector! [20 18 16 14 12 10 8 6 4 2 0]
 » v: to-floatv v
ʳʸˣ»  make vector! [20.0 18.0 16.0 14.0 12.0 10.0 8.0 6.0 4.0 2.0 0.0]
 » v / 6
ʳʸˣ»  make vector! [3.333333333333333 3.0 2.666666666666667 2.333333333333333 2.0 1.6666...

```


 