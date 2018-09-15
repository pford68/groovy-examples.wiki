# Enough Groovy to be dangerous

## Contents
* [Basics](#basics)
* [Default Imports](#default-imports)
* [The `def` keyword](#the-def-keyword)
* [Functions](#functions)
* [Operators](#operators)
   * [Elvis Operator](#the-elvis-operator)
   * [Null-Check Operator](#the-null-check-operator)
   * [Spaceship Operator](#the-spaceship-operator)
   * [Spread Operator](#the-spread-operator)
   * [Spread-Dot Operator](#the-spread-dot-operator)
   * [Object Equality](#object-equality)
* [Truth](#truth)
* [Visibility](#visibility)
* [References](#references)
* [Notes](#notes)

## Basics
* Very similar to Java, but less verbose.
* Groovy is a superset of Java, which means a Java program will run fine in Groovy environment, but vice-versa may or may not run, depending upon whether it’s written in groovy or Java.
* Runs on the JVM, and Groovy scripts can use Java classes.
* Files have `.groovy` extensions
* Semicolons are optional at the end of lines.


## Default Imports
The following packages are automatically imported by Groovy, so you don't have to import them:

```groovy
import java.lang.*
import java.util.*
import java.io.*
import java.net.*
import groovy.lang.*
import groovy.util.*
import java.math.BigInteger
import java.math.BigDecimal
```

## The `def` keyword
It means that datatype or return type of a property/function/method is unspecified, and that Groovy will attempt to infer the type.
* It does declare a standalone function *per se*.  It is a return type.
* If you use a visibility modifier, the presence of `def` is unnecessary.


## Functions
* Can be invoked without parentheses around the parameter list.
* Can take default parameters:
   ```groovy
   def say(msg = 'Hello', name = 'world') {
     "$msg $name!"
   }
 
   // We can invoke 3 signatures:
   // say(), say(msg), say(msg, name)
   assert 'Hello world!' == say()
   // Right most parameter with default value is eliminated first.
   assert 'Hi world!' == say('Hi')
   assert 'Howdy, mrhaki!' == say('Howdy,', 'mrhaki')
   ```
* The `return` statement is optional.  If it is omitted, the last expression in the function body is returned.


## Operators
### <a name="the-elvis-operator"></a>The Elvis Operator: `?:`
A more concise ternary operator which says, "if the expression is null, do this."

```groovy
def sampleText
 
// Normal ternary operator.
def ternaryOutput = (sampleText != null) ? sampleText : 'Hello Groovy!'
 
// The Elvis operator in action. We must read: 'If sampleText is not null assign
// sampleText to elvisOuput, otherwise assign 'Viva Las Vegas!' to elvisOutput.
def elvisOutput = sampleText ?: 'Viva Las Vegas!'
```

### <a name="the-null-check-operator"></a>The Null-Check Operator: `?`
TBD

### <a name="the-spaceship-operator"></a>The Spaceship Operator: `<=>`
TBD

### <a name="the-spread-operator"></a>The Spread Operator: `*`
TBD

### <a name="the-spread-dot-operator"></a>The Spread-Dot Operator: `*.`
TBD

### Equality
#### Object Equality
The `==` operator works with object equality as well.  Groovy overloads the == operator and maps it to the `equals()` method.[1](#object-equality-note)

* This is very different from Java, so when developers are switching back and forth between Groovy and Java mistakes are bound to happen. In Java we use the `==` operator to see if variables are referring to the same object instance. 
* In Groovy we use the `==` operator to see if two objects are the same, in Java we would use the `equals()` method for this. 
* To test if two variables are referring to the same object instance in Groovy we use the `is()` method. 
* The `!=` operator is also overloaded and maps to the `!equals()` statement. 

```groovy
Integer myInt = 42
Integer anotherInt = myInt
Integer newInt = 42
Integer different = 101
 
assert myInt == anotherInt  // In Java: myInt != null && myInt.equals(anotherInt)
assert myInt.is(anotherInt)  // In Java: myInt == anotherInt
 
assert myInt == newInt
 
assert myInt != different
```

## Truth
TBD. See http://groovy-lang.org/semantics.html#Groovy-Truth

## Visibility
* Everything has `public` visibility by default.  
   * This means that if you omit the visibility modifier for a class/method, the visibility is `public`.
* To assign package (default) visibility to a class or method, you must annotate it with `@PackageScope`.

## References
* [Groovy vs. Java](http://javarevisited.blogspot.com/2016/09/10-basic-differences-between-java-and-groovy-programming.html#ixzz4qyfE2V8f)
* [Operators](http://docs.groovy-lang.org/latest/html/documentation/core-operators.html)
* http://groovy-lang.org/semantics.html#_optional_return_keyword
* http://groovy-lang.org/semantics.html#Groovy-Truth
* http://gr8labs.org/getting-groovy/#_operators

## Notes
1. <a name="object-equality-note"> http://mrhaki.blogspot.com/2009/09/groovy-goodness-check-for-object.html