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

To demonstrate its usuage, consider the following JSON file taken from Minecraft:
```javascript
{
    "parent": "block/block",
    "elements": [
        {   "from": [ 0, 0, 0 ],
            "to": [ 16, 16, 16 ],
            "faces": {
                "down":  { "texture": "#down", "cullface": "down" },
                "up":    { "texture": "#up", "cullface": "up" },
                "north": { "texture": "#north", "cullface": "north" },
                "south": { "texture": "#south", "cullface": "south" },
                "west":  { "texture": "#west", "cullface": "west" },
                "east":  { "texture": "#east", "cullface": "east" }
            }
        }
    ]
}
```

Assuming it is in a file name blocks.json, the code to read it would look something like this:
```java
JSonReader reader = new JSonReader(new File("block.json"));
JSonObject json = reader.read();
```
The [JSonObject](https://github.com/Z-Doctor/EasyJSON/JSonObject) would hold a string under the key "parent" and a [JSonArray](https://github.com/Z-Doctor/EasyJSON/JSonArray) under "elements".

Retrieving these values is trivial, regardless of if you know what type of data they are.

Assuming we know these data types, we would:
```java
JSonReader reader = new JSonReader(jsonFile);
JSonObject json = reader.read();

String parent = json.getString("parent");
JSonArray elements = json.getArray("elements");
```
It is slightly different if you do not know their data type, but that is covered [here]().