**This page contains the JSONutils Documentation.**

## Table of Contents
| Class |
| - |
[JSON](#JSON)
[JSONBuilder](#JSONBuilder)
[JSONReader](#JSONReader)
[Message](#Message)

# JSON
The base JSON class contains all basic functions to deal with multi-lined JSONs. Such as creating new files, values in it, reading the JSON and getting all JSON's objects as one HashMap.

## Create an Instance
To create a JSON class instance, it only needs a single input, the JSON desired file.
1. As File
```java
File jFile = new File("example.json"); // creates a Java File instance
JSON jInstance = new JSON(jFile); // creates a new JSON instance with the example file
```
2. As Directory
```java
JSON jInstance = new JSON("/example/dir/file.json"); // creates a new JSON instance using directory as String
```

##

# JSONBuilder


# JSONReader


# Message