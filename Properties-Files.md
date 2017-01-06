## Reading Properties Files

1. Get the file with ``new File("file path")``.
1. Then call ``withInputStream (closure)`` on the File object.

    ```groovy
    propertiesFile.withInputStream {
       properties.load(it)
    }
    ```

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