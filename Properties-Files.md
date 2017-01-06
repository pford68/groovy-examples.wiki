## Reading Properties Files

1. Get the file with ``new File("file path")``.
1. Then call ``withInputStream (closure)`` on the File object.

    ```groovy
    propertiesFile.withInputStream {
       properties.load(it)   // "properties" is a Properties object created above.
    }
    ```
1. Within the `withInputStream` closure, call `load(it)` on the properties instance, as shown in the previous example, and in the example below.
   * "it" is the default closure parameter in Groovy, so it represents the prperties read from the InputStream and is being passed to `properties.load()`.

### Example
For given test.properties file:

```properties
a=1
b=2
```

```groovy
Properties properties = new Properties()
File propertiesFile = new File('test.properties')
propertiesFile.withInputStream {
    properties.load(it)
}

// testing...
def runtimeString = 'a'
assert properties."$runtimeString" == '1'
assert properties.b == '2'
```


## References
* http://stackoverflow.com/questions/20871441/get-values-from-properties-file-using-groovy
* http://paweloczadly.github.io/dev/2014/09/23/groovy-reading-and-writing-to-properties-file