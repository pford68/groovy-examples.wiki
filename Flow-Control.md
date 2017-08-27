There isn't much to say here.  Groovy has the usual structures from other C-based languages.  But its `switch` statement is far more powerful than Java's.  It is more like the `switch` statement JavaScript or in PHP.

## The `switch` statement
The switch statement in Groovy is backwards compatible with Java code; so you can fall through cases sharing the same code for multiple matches.  However, the Groovy switch statement can handle any kind of switch value and different kinds of matching can be performed.

```groovy
def x = 1.23
def result = ""

switch ( x ) {
    case "foo":
        result = "found foo"
        // lets fall through

    case "bar":
        result += "bar"

    case [4, 5, 6, 'inList']:
        result = "list"
        break

    case 12..30:
        result = "range"
        break

    case Integer:
        result = "integer"
        break

    case Number:
        result = "number"
        break

    case ~/fo*/: // toString() representation of x matches the pattern?
        result = "foo regex"
        break

    case { it < 0 }: // or { x < 0 }
        result = "negative"
        break

    default:
        result = "default"
}

assert result == "number"
```

`switch` supports the following kinds of comparisons:
* Class case values match if the switch value is an instance of the class.
* Regular expression case values match if the `toString()` representation of the switch value matches the regex.
* Collection case values match if the switch value is contained in the collection. This also includes ranges (since they are Lists).
* Closure case values match if the calling the closure returns a result which is true according to the Groovy truth.
* If none of the above are used then the case value matches if the case value equals the switch value.[1](#closure-case-value)
  


## The `for loop`
TBD

## References
* http://groovy-lang.org/semantics.html#_switch_case

## Notes
1. <a name="closure-case-value"></a>When using a closure case value, the default `it` parameter is actually the switch value (in the example above, variable `x`).