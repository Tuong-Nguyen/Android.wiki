There are some library which can be used for working with XML:  
* DocumentBuilder: load the XML as DOM
* SAXParser: parse XML as event
* XmlPullParser.

Parse XML using XmlPullParser

```xml
<?xml version="1.0" encoding="utf-8" ?>
<products>
    <product>
        <productId>1</productId>
        <category>Shrubs</category>
        <name>Azalea</name>
        <instructions>Large double. Good grower, heavy bloomer. Early to mid-season, acid loving plants. Plant in moist well drained soil with pH of 4.0-5.5.</instructions>
        <price>15.99</price>
        <photo>california_snow.jpg</photo>
    </product>
</products>
```
