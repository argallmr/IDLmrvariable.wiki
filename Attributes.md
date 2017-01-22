# Variable Attributes

MrVariables have attributes that serve as metadata. This page will describe how to create, alter, retrieve, copy, and delete variable attribute data.

* [Create](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#create)
* [View](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#view)
* [Retrieve](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#retrieve)
* [Alter](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#alter)
* [Copy](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#copy)
* [Delete](https://github.com/argallmr/IDLmrvariable/wiki/Attributes#delete)

-----------------------------------------------------------------

## Create

Attributes can be added to a MrVariable much in the same way that data is added. There are two basic approaches to adding attributes: the `AddAttr` method and bracket overloading. Attributes can also be extracted from complex datatypes such as lists, hashes, and structures.

### `AddAttr` Method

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

### Bracket Overloading

Attributes can be added via bracket overloading

```
mrvar['Attr2'] = 'My Second Attribute.'
```

With this approach, attribute values are overwritten automatically.

```
mrvar['Attr2'] = 'My 2nd Attribute.'
```

### Complex datatypes

The `AddAttr` method accepts complex data types. One can add many attributes at the same time using lists, hashes, and structures

#### From `List`

To add attributes via lists, create an array of attribute names and a list of attribute values. Using the same MrVariable as the previous examples (`mrvar`),

```
;Create an array of names and a list of values
attrNames  = ['ListAttr1', 'ListAttr2', 'ListAttr3']
attrValues = List( 'First List Attribute!', 0B, BIndGen(6) )

;Add the attributes
mrvar -> AddAttr, attrNames, attrValues
```

#### From `Hash`
To turn a `Hash` table into a set of MrVariable attributes, create a hash with attribute names and values as key-value pairs, then add the hash.

```
;Create a hash with attribue names as keys and attribute values as values
attrs = Hash('HashAttr1', 'First Hash Attribute!', $
             'HashAttr2', 15D, $
             'HashAttr3', RandomU(3, 4))

;Add the attributes
mrvar -> AddAttr, attrs
```

#### From Structure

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

## View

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

## Retrieve

-----------------------------------------------------------------

## Alter

-----------------------------------------------------------------

## Delete