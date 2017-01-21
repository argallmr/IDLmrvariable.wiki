# Cache & Retrieve

MrVariables can be stashed away into a variable cache from which they are accessible at any program level. Variables in the cache must have unique names. They can be accessed either by there index within the cache or by their name.

* [Cache](https://github.com/argallmr/IDLmrvariable/wiki/CacheRetrieve#cache-variables)
* [Clobber](https://github.com/argallmr/IDLmrvariable/wiki/CacheRetrieve#clobber)
* [Contents of Cache](https://github.com/argallmr/IDLmrvariable/wiki/CacheRetrieve#contents-of-cache)
* [Retrieve](https://github.com/argallmr/IDLmrvariable/wiki/CacheRetrieve#retrieve)
* [Remove & Delete](https://github.com/argallmr/IDLmrvariable/wiki/CacheRetrieve#remove--delete)

------------------------------------------------------------

## Cache Variables

MrVariables can be placed in the cache from anywhere and at any time. Use the `CACHE` keyword upon instantiation or the `Cache` method after they have been created.

```
;Cache a variable as soon as it is created
mrvar1 = MrVariable( 32, 16, 32, /RANDOM, NAME='FirstVariable', /CACHE )

;Create the variable then cache it
mrvar2 = MrVariable( 12, 18, /INDEX, NAME='SecondVariable' )
mrvar2 -> Cache
```

------------------------------------------------------------

## Contents of Cache

It is helpful to know the contents of the cache, or to retrieve the names of variables that are in the cache. This can be achieved with `MrVar_Names`. Having cached the two variables from the example above, the contents of the cache are displayed as follows.

```
;View the contents of the cache
MrVar_Names
 Index   Name
     0   FirstVariable
     1   SecondVariable
```

To extract variable names from the cache without printing them to the display, provide a named variable.

```
;Extract variable names
MrVar_Names, varnames
Print, varnames
    FirstVariable SecondVariable
```

Additional parameters and keywords and parameters allow you to extract a subset of the variable names.

------------------------------------------------------------

## Clobber

Variables in the cache must have unique names. By default, a variable will clobber a cached variable when it is added to the cache if they share the same name.

```
;Add a new variable to the cache
mrvar3 = MrVariable( 15, /INTEGER, NAME='BestDataEver', /CACHE )
MrVar_Names
 Index   Name
     0   FirstVariable
     1   SecondVariable
     2   BestDataEver

;Clobber the variable we just made by adding a new variable with the same name
mrvar4 = MrVariable( 27, /DOUBLE, NAME='BestDataEver', /CACHE  )
MrVar_Names
 Index   Name
     0   FirstVariable
     1   SecondVariable
     2   BestDataEver
```

To prevent variables from being clobbered, use the `NO_CLOBBER` keyword. In this case, the duplicate name will be changed by appending a `"_#` (`"#"` represents the smallest integer that creates a unique variable name).

```
;Create a variable with the same name, but DO NOT CLOBBER
;   - The NO_CLOBBER keyword is also accepted by the Cache method
mrvar5 = MrVariable( 10, 10, /NORMAL, NAME='BestDataEver', /CACHE, /NO_CLOBBER )
MrVar_Names
 Index   Name
     0   FirstVariable
     1   SecondVariable
     2   BestDataEver
     3   BestDataEver_1
```

------------------------------------------------------------

## Retrieve

Now that variables are in the cache, we need to get them back out again. We do so with the `MrVar_Get` function by providing a variable name or number. In this example, we check that the variable `BestDataEver` was actually clobbered in the previous example.

```
;Get the BestDataEver variable by name and confirm that it is a 27-element DOUBLE array
theVar = MrVar_Get('BestDataEver')
Help, theVar
    THEVAR      "BestDataEver"   <23 (MRVARIABLE)>  DOUBLE    = Array[27]
````

Note that `'BestDataEver'` is at index 2 in the cache. Repeat the previous example, but this time use the index value instead of the name

```
;Get the BestDataEver variable by name and confirm that it is a 27-element DOUBLE array
theVar = MrVar_Get(2)
Help, theVar
    THEVAR      "BestDataEver"   <23 (MRVARIABLE)>  DOUBLE    = Array[27]
````

------------------------------------------------------------

## Remove & Delete

Say you do not want a variable in the cache anymore. You have two options: remove it or delete it. Removing a variable removes it from the cache, but does not destroy it. Let us try that with our `'BestDataEver'` variable.

```
;First, get the variable from the cache
theVar = MrVar_Get('BestDataEver')

;Now remove it from the cache
;   - Also accepts cache indices and MrVariable objects
MrVar_Remove, 'BestDataEver'

;Show that it is not in the cache, but still exists
MrVar_Names
 Index   Name
     0   FirstVariable
     1   SecondVariable
     2   BestDataEver_1
Help, theVar
THEVAR      "BestDataEver"   <23 (MRVARIABLE)>  DOUBLE    = Array[27]
```

Now say that adding `'BestDataEver_1'` was a giant mistake and we want to delete the variable entirely.

```
;First, get the variable from the cache
badVar = MrVar_Get('BestDataEver_1')

;Now remove it from the cache
;   - Also accepts cache indices and MrVariable objects
MrVar_Delete, 'BestDataEver_1'

;Show that it is not in the cache, and has been deleted
MrVar_Names
 Index   Name
     0   FirstVariable
     1   SecondVariable
Help, badVar
BADVAR          OBJREF    = <ObjHeapVar30>
```