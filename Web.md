## Connecting to a URL
### Example: Reading content from a web page

```groovy
// Contents of http://www.mrhaki.com/url.html:
// Simple test document
// for testing URL extensions
// in Groovy.
 
// Convert the URL string to a URL.  This apparently does the fetch too.
def url = "http://www.mrhaki.com/url.html".toURL()
 
assert '''\
Simple test document
for testing URL extensions
in Groovy.
''' == url.text
 
def result = []
// Looping through each line of the web page.
url.eachLine {
    if (it =~ /Groovy/) {
        result << it
    }
}
assert ['in Groovy.'] == result

// Reading each line from the web page 
url.withReader { reader ->
    assert 'Simple test document' == reader.readLine()
```

## Web Scraping
TBD

## References
* http://mrhaki.blogspot.com/2009/10/groovy-goodness-reading-url-content.html
* https://imediava.wordpress.com/2011/08/18/web-scraping-with-groovy-1-of-3/