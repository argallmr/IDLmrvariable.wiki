# Math Operations

Another useful feature of MrVariables is that you can perform math operations on them (again, see the [IDL_Object](http://www.harrisgeospatial.com/docs/IDL_Object.html) overloading methods). The `+`, `-`, `*`, `/`, `^`, `MOD`, `#`, and `##` operators work as they would with any other variable. You can operate one MrVariable on another or a MrVariable on a regular IDL variable. The result is always a new MrVariable. I will demonstrate all cases with the addition operator (`+`), then work exclusively with MrVariables from then on.

 1. [Arithmetic](https://github.com/argallmr/IDLmrvariable/wiki/Math#1-arithmetic)
     1. [Add](https://github.com/argallmr/IDLmrvariable/wiki/Math#11-addition)
     2. [Subtract](https://github.com/argallmr/IDLmrvariable/wiki/Math#12-subtraction)
     3. [Multiply](https://github.com/argallmr/IDLmrvariable/wiki/Math#13-multiplication)
     4. [Divide](https://github.com/argallmr/IDLmrvariable/wiki/Math#14-division)
     5. [Power](https://github.com/argallmr/IDLmrvariable/wiki/Math#15-power)
     6. [MOD](https://github.com/argallmr/IDLmrvariable/wiki/Math#16-mod)
     7. [Pound](https://github.com/argallmr/IDLmrvariable/wiki/Math#17-pound)
     8. [Pound Pound](https://github.com/argallmr/IDLmrvariable/wiki/Math#18-pound-pound)
 2. [Array Truncation](https://github.com/argallmr/IDLmrvariable/wiki/Math#2-array-truncation)
 3. [Inner Product](https://github.com/argallmr/IDLmrvariable/wiki/Math#3-inner-product)
 4. [Outer Product](https://github.com/argallmr/IDLmrvariable/wiki/Math#4-outer-product)

------------------------------------------------------
## 1. Arithmetic

Math operators can be used between to MrVariables, or between a MrVariable and a normal IDL variable (scalars or arrays). All of these cases are demonstrated in the `Addition` section. Note that, internally, it matters on which side of the operator the MrVariable is used. For this reason, the examples are given in duplicate: once with the MrVariable on the left, and once with it on the right.

### 1.1 Addition
We will start with a scalar acting on a MrVariable, then move to arrays, and finally to another MrVariable.

#### 1.1.1 Scalar + MrVariable
The first example adds a scalar to a scalar MrVariable.

```
;Define the data
scalar   = 6
mrscalar = MrVariable([7], NAME='7')

;Add
result1 =   scalar + mrscalar
result2 = mrscalar +   scalar

;Show the results
Print, result1, result2
      13
      13
Help, result1, result2
RESULT1     "6+7"          <25 (MRVARIABLE)>  INT      = 13
RESULT2     "7+6"          <31 (MRVARIABLE)>  INT      = 13
```

Hopefully we all recognize that `6+7=13` and `7+6=13`. Note that `result1` and `result2` are MrVariables and that their names are equivalent to adding the names of the variables. This provides traceability for the operations that were performed on the variable.

Next, let's make the MrVariable an array and add a scalar

```
;Define the variables
scalar  = 2
mrarray = MrVariable( [0, 1, 2, 3, 4, 5], NAME='MrArray' )

;Add
result1 = scalar + mrarray
result2 = mrarray + scalar

;Show results
Print, result1, result2
       2       3       4       5       6       7
       2       3       4       5       6       7
Help, result1, result2
RESULT1     "2+MrArray"    <61 (MRVARIABLE)>  INT      = Array[6]
RESULT2     "MrArray+2"    <67 (MRVARIABLE)>  INT      = Array[6]
```
Again, the results are MrVariables and it does not matter if the MrVariable is to the left or right of the `+` sign.

#### 1.1.2 Array + MrVariable

Moving on to arrays, let's add one array to its opposite so that we wind up with a bunch of zeros.

```
;Define data
array = [1, 2, 3, 4, 5]
mrarray = MrVariable( -array, NAME='MrArray' )

;Add
result1 = array + mrarray
result2 = mrarray + array

;View results
Print, result1, result2
       0       0       0       0       0
       0       0       0       0       0
Help, result1, result2 
RESULT1     "INT[5]+MrArray"   <79 (MRVARIABLE)>  INT      = Array[5]
RESULT2     "MrArray+INT[5]"   <85 (MRVARIABLE)>  INT      = Array[5]
```

#### 1.1.3 MrVariable + MrVariable

Now for the fun stuff: adding two MrVariables. And since the result is also a MrVariable, you will never have to deal with the boring _old_ variables again!

```
;Define data
mrarray1 = MrVariable( [1, 1, 1, 1, 1], NAME='Ones' )
mrarray2 = MrVariable( [2, 2, 2, 2, 2], NAME='Twos' )

;Add
result1 = mrarray1 + mrarray2
result2 = mrarray2 + mrarray1

;View Results
Print, result1, result2
       3       3       3       3       3
       3       3       3       3       3
Help, result1, result2
RESULT1     "Ones+Twos"    <121 (MRVARIABLE)>  INT      = Array[5]
RESULT2     "Twos+Ones"    <127 (MRVARIABLE)>  INT      = Array[5]
```

------------------------------------------------------
### 1.2 Subtraction

Subtracting one array from another

```
;Define the data
mrvar1 = MrVariable( [5,4,3,2,1] )
mrvar2 = MrVariable( [1,1,1,1,1] )

;Subtract the two variables
result = mrvar1 - mrvar2

;Show the results
Print, result
       4       3       2       1       0
```

------------------------------------------------------
### 1.3 Multiplication

Double the contents of a MrVariable

```
;Define the data
mrvar1 = MrVariable( [8,3,5,1] )
mrvar2 = MrVariable( 2 )

;Subtract the two variables
result = mrvar1 * mrvar2

;Show the results
Print, result
      16       6      10       2
```

------------------------------------------------------
### 1.4 Division

Divide an array of even numbers by an array of odd numbers

```
;Define the data
mrvar1 = MrVariable( [2.0, 4.0, 6.0, 8.0, 10.0] )
mrvar2 = MrVariable( [1.0, 3.0, 5.0, 7.0,  9.0] )

;Subtract the two variables
result = mrvar1 / mrvar2

;Show the results
Print, result
      2.00000      1.33333      1.20000      1.14286      1.11111
```

------------------------------------------------------
### 1.5 MOD

Modulus between two arrays

```
;Create the data
mrvar1 = MrVariable( [0.1, 3.0, 10.0] )
mrvar2 = MrVariable( [1.0, 2.0, 10.0] )

;Take modulus
result = mrvar1 MOD mrvar2

;Show results
Print, result
     0.100000      1.00000      0.00000
```

------------------------------------------------------
### 1.6 Power

Raise a number to an increasing power

```
;Create data
mrvar1 = MrVariable( 3 )
mrvar2 = MrVariable( [0, 1, 2, 3, 4, 5] )

;Raise to power
result = mrvar1 ^ mrvar2

;Show results
       1       3       9      27      81     243
```

------------------------------------------------------
### 1.7 Pound

Rotate the y-unit vector 90 degrees about the x-axis

------------------------------------------------------
### 1.8 Pound Pound


------------------------------------------------------
## 2. Array Truncation

In IDL, if two arrays of difference sizes are added together, the result is the size of the smaller array.

```
;Create the data
array1 = [1,2,3,4,5]
array2 = [1,2,3]

;Add the two arrays
result = array1 + array2

;Show results
Print, result
       2       4       6
Help, result
RESULT          INT       = Array[3]
```

MrVariables follow this same rule.

```
;Create the data
mrarray1 = MrVariable([1,2,3,4,5], NAME='LongArray')
mrarray2 = MrVariable([1,2,3],     NAME='ShortArray')

;Add the two arrays
result = mrarray1 + mrarray2

;Show results
Print, result
       2       4       6
Help, result
RESULT      "LongArray+ShortArray"   <151 (MRVARIABLE)>  INT      = Array[3]
```


------------------------------------------------------
## 3. Inner Product

------------------------------------------------------
## 4. Outer Product
adfaf