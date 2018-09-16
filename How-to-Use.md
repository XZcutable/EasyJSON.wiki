There are several JSON based classes, but the one that you will need to use EasyJSON is zdoctor.commons.json.JSonReader. To start you would create a new instance of JSonReader. A JSonReader needs either a file (assumed to be text in a JSON format) or a string (in the JSON format).

```java
JSonReader reader = new JSonReader(jsonFile);
```

After creating the reader, you call read. If the JSON file or string was able to be parsed, it will return a JSonObject that holds all the data, otherwise, it will be null.

```java
JSonReader reader = new JSonReader(jsonFile);
JSonObject json = reader.read();
```

From there, a JSonObject is a HashMap with its keys being strings and its values being [JSonValues](https://github.com/Z-Doctor/EasyJSON/JSonValues).

And that's all. No need to look iterate through the JSON, EasyJSON parses the data itself.