## Contents
* [Overview](#overview)
   * [Direct Field Access Operator](#direct-field-access-operator-)
   * [Elvis Operator](#elvis-operator-)
   * [Membership Operator](#membership-operator-in)
   * [Method Pointer Operator](#method-pointer-operator-)
   * [Null-Safe Operator](#null-safe-operator-)
   * [Spaceship Operator](#spaceship-operator-)
   * [Spread Operator](#spread-operator-)
* [Operator Overloading](#operator-overloading)


## Overview
Groovy uses the same operators as in Java, but adds some others.

### Direct field access operator: `.@`
The use of `.@` forces usage of the field instead of the getter for that field.

Example:
```groovy
class User {
    public final String name                 
    User(String name) { this.name = name}
    String getName() { "Name: $name" }       
}
def user = new User('Bob')
assert user.name == 'Name: Bob' 
```             

Here the `user.name` call triggers a call to the getter for name. If you want to retrieve the field instead of calling the getter, you can use the direct field access operator:

```groovy
assert user.@name == 'Bob'  
```                 


### Elvis Operator: `?:`
A more concise ternary operator which says, "if the expression is null, do this."

```groovy
def sampleText
 
// Normal ternary operator.
def ternaryOutput = (sampleText != null) ? sampleText : 'Hello Groovy!'
 
// The Elvis operator in action. We must read: 'If sampleText is not null assign
// sampleText to elvisOuput, otherwise assign 'Viva Las Vegas!' to elvisOutput.
def elvisOutput = sampleText ?: 'Viva Las Vegas!'
```


### Membership Operator: `in`
The membership operator (`in`) is equivalent to calling the `isCase` method. In the context of a List, it is equivalent to calling `contains`, like in the following example:

```groovy
def list = ['Grace','Rob','Emmy']
assert ('Emmy' in list)                     
// equivalent to calling list.contains('Emmy') or list.isCase('Emmy')
```


### Method pointer operator: `.&`
The method pointer operator (`.&`) call be used to store a reference to a method in a variable, in order to call it later:

```groovy
def str = 'example of method reference'            
def fun = str.&toUpperCase                         
def upper = fun()                                  
assert upper == str.toUpperCase()
```                  

In this example:
* the `str` variable contains a String
* we store a reference to the `toUpperCase` method on the `str` instance inside a variable named `fun`
* `fun` can be called like a regular method

There are multiple advantages in using method pointers. First of all, the type of such a method pointer is a groovy.lang.Closure, so it can be used in any place a closure would be used. In particular, it is suitable to convert an existing method for the needs of the strategy pattern:

#### Use of methods points for the Strategy pattern
```groovy
def transform(List elements, Closure action) {                    
    def result = []
    elements.each {
        result << action(it)
    }
    result
}
String describe(Person p) {                                       
    "$p.name is $p.age"
}
def action = this.&describe                                       
def list = [
    new Person(name: 'Bob',   age: 42),
    new Person(name: 'Julia', age: 35)]                           
assert transform(list, action) == ['Bob is 42', 'Julia is 35']   
```
In this example:
* the transform method takes each element of the list and calls the action closure on them, returning a new list
* we define a function that takes a Person and returns a String
* we create a method pointer on that function
* we create the list of elements we want to collect the descriptors
* the method pointer can be used where a Closure was expected


### Null-Safe Operator: `?.`
Used to avoid a `NullPointerException`. Typically when you have a reference to an object you might need to verify that it is not null before accessing methods or properties of the object. To avoid this, the null-safe operator will simply return `null` instead of throwing an exception, like so:

```groovy
def person = Person.find { it.id == 123 }    
def name = person?.name                      
assert name == null
```   
In this example:                       
* `find` will return a `null` instance
* use of the null-safe operator prevents a `NullPointerException`
* result is null


### Spaceship Operator: `<=>`
The spaceship operator (`<=>`) delegates to the `compareTo` method:

```groovy
assert (1 <=> 1) == 0
assert (1 <=> 2) == -1
assert (2 <=> 1) == 1
assert ('a' <=> 'z') == -1
```

### Spread Operator: `*.`
The Spread Operator (`*.`) is used to invoke an action on all items of an aggregate object. It is equivalent to calling `collect()` on a Collection, calling the action on each item and collecting the result into a list:

```groovy
class Car {
    String make
    String model
}
def cars = [
       new Car(make: 'Peugeot', model: '508'),
       new Car(make: 'Renault', model: 'Clio')]       
def makes = cars*.make                                
assert makes == ['Peugeot', 'Renault'] 
```               
In this example, we:
* build a list of Car items. The list is an aggregate of objects.
* call the spread operator on the list, accessing the make property of each item
* return a list of strings containing the values of `make` for each Car.

The spread operator can be used on any class which implements the Iterable interface:

#### Spreading method arguments
You can convert a List to the arguments of a method call:

```groovy
int function(int x, int y, int z) {
    x*y+z
}


// you can call the method without having to define intermediate variables
def args = [4,5,6]
assert function(*args) == 26

//It is even possible to mix normal arguments with spread ones:
args = [4]
assert function(*args,5,6) == 26
```

#### Spreading list items
When used inside a list literal, the spread operator acts as if the spread element contents were inlined into the list, equivalent to using `addAll()`:

```groovy
def items = [4,5]                      
def list = [1,2,3,*items,6]            
assert list == [1,2,3,4,5,6]
```           
* items is a list
* we want to insert the contents of the items list directly into list without having to call `addAll`
* the contents of items has been merged into the list


#### Spreading map items
The spread map operator works in a similar manner as the spread list operator, but for maps. It allows you to merge the contents of a map into another map literal.  In the case of maps, the operator is a `*:`.
```groovy
def m1 = [c:3, d:4]                   
def map = [a:1, b:2, *:m1]            
assert map == [a:1, b:2, c:3, d:4]   
``` 
* m1 is the map that we want to inline
* we use the `*:m1` notation to spread the contents of m1 into map
* map contains all the elements of m1

The position of the spread map operator is relevant, like illustrated in the following example:
```groovy
def m1 = [c:3, d:4]                   
def map = [a:1, b:2, *:m1, d: 8]      
assert map == [a:1, b:2, c:3, d:8]    
```
* m1 is the map that we want to inline
* we use the `*:m1` notation to spread the contents of m1 into map, but redefine the key d after spreading
* map contains all the expected keys, but d was redefined


## Operator Overloading
While Groovy can use the same operators as Java, operators are all implemented by methods in Groovy. This means we can do operator overriding in our own classes. This is very useful and can make more concise code.

### Operators and their corresponding methods
|Operator|Method|
|--------|------|
|a + b|a.plus(b)
|a - b|a.minus(b)
|a * b|a.multiply(b)
|a ** b|a.power(b)
|a / b|a.div(b)
|a % b|a.mod(b)
|a \| b|a.or(b)
|a & b|a.and(b)
|a ^ b|a.xor(b)
|a++ or ++a|a.next()
|a-- or --a|a.previous()
|a[b]|a.getAt(b)
|a[b] = c|a.putAt(b, c)
|a << b|a.leftShift(b)
|a >> b|a.rightShift(b)
|a >>> b|a.rightShiftUnsigned(b)
|switch(a) { case(b) : }|b.isCase(a)
|~a|a.negate()
|-a|a.negative()
|+a|a.positive()
|a == b|a.equals(b)
|a != b|! a.equals(b)
|a <⇒ b|a.compareTo(b)
|a > b|a.compareTo(b) > 0
|a >= b|a.compareTo(b) >= 0
|a < b|a.compareTo(b) < 0
|a ⇐ b|a.compareTo(b) ⇐ 0


### Example: Overloading `+`
```groovy
class Money {
   def amount

   Money plus(Money other) {
       new Money(amount: this.amount + other.amount)
   }

   boolean equals(Object other) {
       amount == other.amount
   }

   int hashCode() {
       amount.hashCode()
   }

   String toString() {
       amount
   }
}

def m1 = new Money(amount: 100)
def m2 = new Money(amount: 1)

assert (m1 + m2).amount == 101  // plus()
assert m1 + m2 == new Money(amount: 101)  // equals() and plus()
```



## References
* http://groovy-lang.org/operators.html
* http://gr8labs.org/getting-groovy/#_operator_overloading