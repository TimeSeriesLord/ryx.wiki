# Vectors

Any vector contains data elements of  the  same  datatype! A  vector is a datatype! of ryx. 

In ryx, there are two ways to express a vector, the vector! datatype! and the block! datatype!

# Blocks as Vectors

Ordinarily, a block! can have data various of datatype!(s). Such a block! is not a true vector. You can test to see if a block that you have is a true vector by this:


```
» tv: 0 .. 6
 ʳʸˣ»  [0 1 2 3 4 5 6]

» truevector? tv
ʳʸˣ»  true

```

# Vectors as Vectors

If a block passes the test, certainly, you can convert it to a vector! type.

```
» tv: vector tv
ʳʸˣ»  make vector! [0 1 2 3 4 5 6]
```

# Working with Vectors

What you can do with true scalars, you can do with true vectors.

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

# Intel About Vectors

```
 » v: vec 10 .. 0
ʳʸˣ»  make vector! [10 9 8 7 6 5 4 3 2 1 0]
 » last v
ʳʸˣ»  0
 » first v
ʳʸˣ»  10
 » fifth v
ʳʸˣ»  6
 » v/7
ʳʸˣ»  4
 » v/3
ʳʸˣ»  8
 » head v
ʳʸˣ»  make vector! [10 9 8 7 6 5 4 3 2 1 0]
 » tail v
ʳʸˣ»  make vector! []
 » length? v
ʳʸˣ»  11
 » count? v
ʳʸˣ»  11
```