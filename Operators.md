## Contents
* [Overview](#overview)
   * [Elvis Operator](#the-elvis-operator)
   * [Null-Check Operator](#the-null-check-operator-)
   * [Spaceship Operator](#the-spaceship-operator)
   * [Spread Operator](#the-spread-operator)
   * [Spread-Dot Operator](#the-spread-dot-operator)
   * [Object Equality](#object-equality)
* [Operator Overloading](#operator-overloading)


## Overview
Groovy uses the same operators as in Java, but adds some others.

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

### Direct field access operator: `@.`
TBD

### The Null-Check Operator: `?.`
TBD

### <a name="the-spaceship-operator"></a>The Spaceship Operator: `<=>`
TBD

### <a name="the-spread-operator"></a>The Spread Operator: `*`
TBD

### <a name="the-spread-dot-operator"></a>The Spread-Dot Operator: `*.`
TBD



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