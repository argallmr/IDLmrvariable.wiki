# Variable Attributes

MrVariables have attributes that serve as metadata. This page will describe how to create, alter, retrieve, copy, and delete variable attribute data.

1. [Create](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#1-create)
2. [View](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#2-view)
3. [Retrieve](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#3-retrieve)
4. [Alter](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#4-alter)
5. [Copy](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#5-copy)
6. [Delete](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#6-delete)

-------------------------------------------------------------------

## 1. Create

Attributes can be added to a MrVariable much in the same way that data is added. There are two basic approaches to adding attributes: the `AddAttr` method and bracket overloading. Attributes can also be extracted from complex datatypes such as lists, hashes, and structures.

### 1.1 `AddAttr` Method

The `AddAttr` method takes an attribute name and value and adds it to the MrVariable.

```
;Create a variable
mrvar = MrVariable(32, 16, /RANDOM, NAME='AddingAttributes', /CACHE)

;Add an attribute
mrvar -> AddAttr, 'Attr1', 'My First Attribute!'
```

If an attribute with the same name already exists, an error will be thrown unless the `OVERWRITE` keyword is set.

```
;If the attribute already exists, an error will occur
mrvar -> AddAttr, 'Attr1', 'My 1st Attribute!'
% MRVARIABLE::SETATTRIBUTEVALUE: Cannot set attribute value. Attr already exists: "Attr1".
% Execution halted at: $MAIN$

;Unless we set the OVERWRITE keyword
mrvar -> AddAttr, 'Attr1', 'My 1st Attribute!', /OVERWRITE
```

### 1.2 Bracket Overloading

Attributes can be added via bracket overloading

```
mrvar['Attr2'] = 'My Second Attribute.'
```

With this approach, attribute values are overwritten automatically.

```
mrvar['Attr2'] = 'My 2nd Attribute.'
```

### 1.3 Complex datatypes

The `AddAttr` method accepts complex data types. One can add many attributes at the same time using lists, hashes, and structures

#### 1.3.1 From `List`

To add attributes via lists, create an array of attribute names and a list of attribute values. Using the same MrVariable as the previous examples (`mrvar`),

```
;Create an array of names and a list of values
attrNames  = ['ListAttr1', 'ListAttr2', 'ListAttr3']
attrValues = List( 'First List Attribute!', 0B, BIndGen(6) )

;Add the attributes
mrvar -> AddAttr, attrNames, attrValues
```

#### 1.3.2 From `Hash`
To turn a `Hash` table into a set of MrVariable attributes, create a hash with attribute names and values as key-value pairs, then add the hash.

```
;Create a hash with attribue names as keys and attribute values as values
attrs = Hash('HashAttr1', 'First Hash Attribute!', $
             'HashAttr2', 15D, $
             'HashAttr3', RandomU(3, 4))

;Add the attributes
mrvar -> AddAttr, attrs
```

#### 1.3.3 From Structure

Structures are similar to hashes. Structure tags serve as attribute names, while the corresponding value becomes the attribute value.

```
;Create a structure
attrs = { StructAttr1: 'First Structure Attribute!', $
          StructAttr2: ['AAA', 'BBB', 'CCC'], $
          StructAttr3: ULon64Arr(4) }

;Add the attributes
mrvar -> AddAttr, attrs
```

-----------------------------------------------------------------

## 2. View

Now that we have loaded variable full of attributes, let's view the contents of the attribute. This is done with the `Help` method. It combines the output of the `Help` procedure, which provides information about the MrVariable, with information about each of its attributes.

```
;Information about the variable
mrvar -> Help
"AddingAttributes"   <23 (MRVARIABLE)>  FLOAT    = Array[32,16]
  Attr1          My 1st Attribute!
  Attr2          My 2nd Attribute.
  HashAttr1      First Hash Attribute!
  HashAttr2      15.000000
  HashAttr3      [0.550798,0.0707249,0.708148,0.839949]
  ListAttr1      First List Attribute!
  ListAttr2      0
  ListAttr3      [0,1,2,3,4,5]
  STRUCTATTR1    First Structure Attribute!
  STRUCTATTR2    [AAA,BBB,CCC]
  STRUCTATTR3    [0,0,0,0]
```

-----------------------------------------------------------------

## 3. Retrieve

Attribute values can be extracted from the MrVariable with the `GetAttrValue` method or by bracket overloading. In either case, the attribute must exist and the attribute name is case sensitive.

### 3.1 `GetAttrValue` Method

This method retrieves the value of a single attribute. Continuing with our `mrvar` object from the examples above, lets pull out the first attribute we added

```
;Get the attribute value for 'Attr1'
attrValue = mrvar -> GetAttrValue('Attr1')
Print, attrValue
    My 1st Attribute!
```

### 3.2 Bracket Overloading
The same principle applies to bracket overloading. We can repeat the same example without an explicit method call:

```
;Retrieve and print the attribute value
attrValue = mrvar['Attr1']
print, attrValue
    My 1st Attribute!
```

-----------------------------------------------------------------

## 4. Alter
In [Section 1.2](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#12-bracket-overloading), we got a glimpse of altering attribute values with bracket overloading. We will repeat the example here and also demonstrate the `SetAttrValue` method.

### 4.1 `SetAttrValue` Method
The `SetAttrMethod` allows you to set attribute values. It accepts single attribute name-value pairs, or multiple pairs passed in through complex datatypes, as in [Section 1.3](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#13-complex-datatypes). Here, we simply demonstrate setting a single attribute.

```
;Save the old attribute value for confirmation
oldValue = mrvar['Attr2']
mrvar -> SetAttrValue, 'Attr2', 'I changed it!'
Help, oldValue, mrvar['Attr2']
    OLDVALUE        STRING    = 'My 2nd Attribute.'
    <Expression>    STRING    = 'I changed it!'
```

Note that if an attribute does not already exist, its value cannot be set unless the `CREATE` keyword is set.

```
;Try to set the value of an attribute that does not exist
mrvar -> SetAttrValue, 'non_existent_attr', 'Please work!'
% MRVARIABLE::SETATTRIBUTEVALUE: Cannot set attribute value. Attr does not exist: "non_existent_attr".

;Now use the CREATE keyword
mrvar -> SetAttrValue, 'non_existent_attr', 'Please work!', /CREATE
Print, mrvar['non_existent_attr']
    Please work!
```

### 4.2 Bracket Overloading
By using bracket overloading, attributes can be set and altered without pesky method calls or special keywords. It just works. Let's use it to change the value of this "non_existent_attr".

```
;Create a new attribute
mrvar['non_existent_attr'] = 'Well, it definitely exists now.'
Print, mrvar['non_existent_attr']
    Well, it definitely exists now.
```

-----------------------------------------------------------------

## 5. Copy
Attributes can be copied from one MrVariable to another. One, some, or all of the attributes can be copied at a single go.

```
;Create a new variable and copy a single attribute
mrvar2 = MrVariable()
mrvar -> CopyAttrTo, mrvar2, 'Attr1'
mrvar2 -> Help
"MrVariable"   <194 (MRVARIABLE)>  UNDEFINE = Array[0]
  Attr1    My 1st Attribute!

;Copy two more attributes
mrvar -> CopyAttrTo, mrvar2, ['Attr2', 'HashAttr3']
"MrVariable"   <194 (MRVARIABLE)>  UNDEFINE = Array[0]
  Attr1        My 1st Attribute!
  Attr2        I changed it!
  HashAttr3    [0.550798,0.0707249,0.708148,0.839949]

;Copy all attributes
;   - Not that since we have already copied several, we need to set the OVERWRITE keyword
mrvar -> CopyAttrTo, mrvar2, /OVERWRITE
"MrVariable"   <194 (MRVARIABLE)>  UNDEFINE = Array[0]
  Attr1                My 1st Attribute!
  Attr2                I changed it!
  HashAttr1            First Hash Attribute!
  HashAttr2            15.000000
  HashAttr3            [0.550798,0.0707249,0.708148,0.839949]
  ListAttr1            First List Attribute!
  ListAttr2            0
  ListAttr3            [0,1,2,3,4,5]
  STRUCTATTR1          First Structure Attribute!
  STRUCTATTR2          [AAA,BBB,CCC]
  STRUCTATTR3          [0,0,0,0]
  non_existent_attr    Well, it definitely exists now.
```

-----------------------------------------------------------------

## 6. Delete
To delete attributes, send the names of the attributes you wish to delete to the `DeleteAttr` method. We will remove the structure attributes.

```
;Show the attributes before removing any
mrvar -> Help
"AddingAttributes"   <1 (MRVARIABLE)>  FLOAT    = Array[32,16]
  Attr1                My 1st Attribute!
  Attr2                I changed it!
  HashAttr1            First Hash Attribute!
  HashAttr2            15.000000
  HashAttr3            [0.550798,0.0707249,0.708148,0.839949]
  ListAttr1            First List Attribute!
  ListAttr2            0
  ListAttr3            [0,1,2,3,4,5]
  STRUCTATTR1          First Structure Attribute!
  STRUCTATTR2          [AAA,BBB,CCC]
  STRUCTATTR3          [0,0,0,0]
  non_existent_attr    Well, it definitely exists now.

;Remove some attributes
mrvar -> RemoveAttr, ['non_existent_attr', 'STRUCTATTR1', 'STRUCTATTR2', 'STRUCTATTR3']
mrvar -> Help
"AddingAttributes"   <1 (MRVARIABLE)>  FLOAT    = Array[32,16]
  Attr1        My 1st Attribute!
  Attr2        I changed it!
  HashAttr1    First Hash Attribute!
  HashAttr2    15.000000
  HashAttr3    [0.550798,0.0707249,0.708148,0.839949]
  ListAttr1    First List Attribute!
  ListAttr2    0
  ListAttr3    [0,1,2,3,4,5]
```