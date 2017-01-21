# Create a MrVariable

MrVariables are objects that inherit [`IDL_Object`](http://www.harrisgeospatial.com/docs/IDL_Object.html) in such a way that they behave like regular variables, but with numerous bonus features. On this page, I demonstrate the different ways to create a variable. See the other sections for additional features.

Create variables
* [With an Array](https://github.com/argallmr/IDLmrvariable/wiki/Create#with-an-array)
* [With the `SetData` Method](https://github.com/argallmr/IDLmrvariable/wiki/Create#with-the-setdata-method)
* [Like `Make_Array`, `RandomU` or `RandomN`](https://github.com/argallmr/IDLmrvariable/wiki/Create#like-make_array-randomu-or-randomn)
* [With `ToArray`](https://github.com/argallmr/IDLmrvariable/wiki/Create#with-to_array)

-----------------------------------------------------------------------

## With an Array

The most straight-forward way of creating a MrVariable is to use an existing array.

```
;Create an array and turn it into a MrVariable
array = FindGen(100)
mrvar = MrVariable(array)

;Check that it worked
Help, mrvar
    MRVAR       "MrVariable"   <1 (MRVARIABLE)>  FLOAT    = Array[100]
```

You might notice that the output of the `Help` procedure is a little different. MrVariables can be given names. In this case, `mrvar` is named `"MrVariable"`. It is an object of type `MRVARIABLE` and is also a `FLOAT` array with 100 elements. You can change a variable's `NAME` with the `SetName` method.

```
mrvar -> SetName, 'NewName'
```

-----------------------------------------------------------------------

## With the `SetData` Method
The MrVariable data can be altered via the `SetData` method. It applies to empty variables, as you will see below, and to variables with data already in them, as with the variable created above.

```
;Create an empty variable
myvar = MrVariable(NAME='EmptyVar')
Help, myvar
    MYVAR       "EmptyVar"     <7 (MRVARIABLE)>  UNDEFINE = Array[0]

;Set the variable data
myvar -> SetData, RandomU(1, 100, 3)
myvar -> SetName, 'RandomData'
Help, myvar
    MYVAR       "RandomData"   <7 (MRVARIABLE)>  FLOAT    = Array[100,3]
```

-----------------------------------------------------------------------

## Like `Make_Array`, `RandomU`, or `RandomN`
You can also create a MrVarialbe in the same manner as `Make_Array` by providing the dimension sizes and other information. Just pass in scalar inputs or use the `MAKE` keyword

```
;Pass in scalar inputs to define dimension sizes
myvar = MrVariable(16, 32, 12, /DCOMPLEX, /INDEX, NAME='Make_Array')
Help, myvar
    MYVAR       "Make_Array"   <25 (MRVARIABLE)>  FLOAT    = Array[16,32,12]

;Specify dimension sizes as an array and use the MAKE keyword
myvar = MrVariable( [16, 32, 12], /MAKE /DCOMPLEX, /INDEX, NAME='Make_Array')
Help, myvar
    MYVAR       "Make_Array"   <31 (MRVARIABLE)>  FLOAT    = Array[16,32,12]
```

In a similar way, you can create variables with random data via `RandomU` or `RandomN`. Use the `RANDOM` keyword for uniformly distributed data (i.e. `RandomU`) and the `NORMAL` keyword for normally distributed data (i.e. `RandomN`).

```
;Create uniformly distributed random data
myrandu = MrVariable(12, 4, 6, /RANDOM, SEED=6, NAME='RandomU')
Help, myrandu
    MYRANDU     "RandomU"      <37 (MRVARIABLE)>  FLOAT    = Array[12,4,6]

;Create normally distributed data
myrandn = MrVariable(10, /NORMAL, SEED=2, NAME='RandomU')
Print, myrandn
    -1.30311    -0.264848     0.641980    0.0712087    -0.652074     -2.76538     -1.76749    -0.784275    -0.917929    -0.450673
```

-----------------------------------------------------------------------

## With `To_Array`
If you have complex data types like structures, lists, or hashes, they can be converted into MrVariables so long as each element or field can be concatenated along the specified dimension. In this example, I will create a structure of three datasets that we want to concatenate into a single MrVariable along the 2nd dimension.

```
;Create a structure
struct = { data1: FindGen(4,  5, 3), $
           data2: FindGen(4,  7, 3), $
           data3: FindGen(4, 18, 3) $
         }

;Convert to a MrVariable
myvar = MrVariable( struct, /TO_ARRAY, DIMENSION=2 )
Help, myvar
    MYVAR       "MrVariable"   <69 (MRVARIABLE)>  FLOAT    = Array[4,30,3]
```