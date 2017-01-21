# Data Access

A MrVariable's data can be accessed and altered in a variety of ways. First, with the `GetData` and `SetData` methods; second, via bracket overloading, and third, with the `DATA` attribute. Each will be demonstrated below.

 * [GetData & SetData](https://github.com/argallmr/IDLmrvariable/wiki/DataAccess#getdata--setdata)
 * [Bracket Overloading](https://github.com/argallmr/IDLmrvariable/wiki/DataAccess#bracket-overloading)
   * [Element Zero](https://github.com/argallmr/IDLmrvariable/wiki/DataAccess#element-zero)
 * [Bracket Overloading](https://github.com/argallmr/IDLmrvariable/wiki/DataAccess#bracket-overloading)
 * [DATA Attribute](https://github.com/argallmr/IDLmrvariable/wiki/DataAccess#data-attribute)

-----------------------------------------------------------------------

## `GetData` & `SetData`

We will start by creating an empty MrVariable object, setting its data, and then retrieving the data array from the object.

```
;Create the variable and set its data
theVar  = MrVariable()
theVar -> SetData, BIndGen(255)

;Retreive the data
theData = theVar -> GetData()
Help, theData
    THEDATA         BYTE      = Array[255]
```

-----------------------------------------------------------------------

## Bracket Overloading

Subsets of data can be manipulated with bracket overloading, just like any normal array of data. Here, we make an array then change and extract subsets of its data.

```
;Create a MrVariable
mrvar = MrVariable( 5, 5, /BYTE )
Print, mrvar
   0   1   2   3   4
   5   6   7   8   9
  10  11  12  13  14
  15  16  17  18  19
  20  21  22  23  24

;Now, alter a subset of the data
mrvar[15:23] = 0
Print, mrvar
   0   1   2   3   4
   5   6   7   8   9
  10  11  12  13  14
   0   0   0   0   0
   0   0   0   0  24

;Extract the first ten elements
firstTen = MrVar[0:10]
print, firstTen
   0   1   2   3   4   5   6   7   8   9  10
```

### Element Zero
The 0-th element is special when it comes to bracket overloading. With IDL variables, accessing the 0-th element of a scalar returns the scalar.

```
scalar = 5
Help, scalar[0]
    <Expression>    INT       =        5
```

To follow the same convention, the 0-th element of a single MrVariable object returns the scalar object, NOT the 0-th element of the stored data array.

```
theVar = MrVariable(3, 10, /INT)
Help, theVar[0]
    <Expression>"MrVariable"   <73 (MRVARIABLE)>  INT      = Array[3,10]
```

This is to avoid handling arrays of MrVariable objects differently from scalar MrVariable objects. In order to access element zero, make index zero a 1-element array

```
Help, theVar[ [0] ]
    <Expression>    INT       =        0
```

-----------------------------------------------------------------------

## `DATA` Attribute

As you will see later, MrVariables can be given attributes. The first handy attribute is the `'DATA'` attribute. It allows you to retrieve or set the intrinsic array as you would with the `GetData` and `SetData` methods. It bypasses the method calls and avoids having to specify specific index ranges. Here, we repeat the [example above](https://github.com/argallmr/IDLmrvariable/wiki/DataAccess#getdata--setdata), but this time with the `'DATA'` attribute.

```
;Create the variable and set its data
theVar         = MrVariable()
theVar['DATA'] = BIndGen(255)
Help, theVar               
THEVAR      "MrVariable"   <79 (MRVARIABLE)>  BYTE     = Array[255]

;Retreive the data
Help, theVar['DATA']
    <Expression>    BYTE      = Array[255]
```