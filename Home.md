# Enough Groovy to be dangerous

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

## Operators
### The Elvis Operator
A more concise ternary operator: `?:`

```groovy
def sampleText
 
// Normal ternary operator.
def ternaryOutput = (sampleText != null) ? sampleText : 'Hello Groovy!'
 
// The Elvis operator in action. We must read: 'If sampleText is not null assign
// sampleText to elvisOuput, otherwise assign 'Viva Las Vegas!' to elvisOutput.
def elvisOutput = sampleText ?: 'Viva Las Vegas!'
```

## Visibility
* Everything has `public` visibility by default.  
   * This means that if you omit the visibility modifier for a class/method, the visibility is `public`.
* To assign package (default) visibility to a class or method, you must annotate it with `@PackageScope`.