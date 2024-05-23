

Welcome to the API Documentation for Pson. This section provides detailed information about the classes, methods, and parameters available in the library. Each entry includes descriptions, usage examples, and links to the relevant source code.

## Table of Contents

1. [Parser](#Parser)
2. [Pson](#Class_Pson)
    - [fromString](#class1)
    - [fromFile](#class2)
    - [toFile](#class3)
    - ...
3. [Method Documentation](#method-documentation)
    - [Class1 Methods](#class1-methods)
    - [Class2 Methods](#class2-methods)
    - ...
4. [Parameter Documentation](#parameter-documentation)
5. [Code Examples](#code-examples)
***
## Parser  ``(nl.klimdanick.nl.Parser)``

### Class Pson: ``(static methods only)``
#### Methods:
***
#### Static JsonObject fromString(String jsonString)
this method parses an Json string to an Json object.
##### Parameters:
* String jsonString: the string to parse
##### Returns:
* JsonObject
##### Example:
```java
import nl.klimdanick.Parser.Pson;
import nl.klimdanick.DataStructure.JsonObject;

public class Example{
	public static void main(String[] args) {
		JsonObject jsonObj = Pson.fromString("{\"name\": \"klimdanick\", \"age\": 20}");
		System.out.println(jsonObj);
	}
}
```
* * *

#### Static boolean writeToFile(JsonObject obj, String path, [boolean overwride: default false])
Stores a json object in a file.
##### Parameters:
* JsonObject obj: the json object to store.
* String path: path to the file to write the json to.
* boolean overwride (Optional): default to false, if true overwrite the file if it already exists
##### Returns:
* boolean: true if writen succesfully
##### Example:
```java
import nl.klimdanick.Parser.Pson;
import nl.klimdanick.DataStructure.JsonObject;

public class Example{
	public static void main(String[] args) {
		JsonObject obj = new JsonObject().set("name", "klimdanick").set("age", 20);
		Pson.writeToFile(obj, "./example.json");
	}
}
```
* * *

#### Static JsonObject readFromFile(String path)
Parses a json file.
##### Parameters:
* String path: path to the file to read the json from;
##### Returns:
* JsonObject: the parsed object
##### Example:
```java
import nl.klimdanick.Parser.Pson;
import nl.klimdanick.DataStructure.JsonObject;

public class Example{
	public static void main(String[] args) {
		JsonObject obj = Pson.readFromFile("./example.json"); 
		System.out.println(obj);
	}
}
```
* * *
## DataStructure``(nl.klimdanick.nl.DataStructure)``

### Class JsonObject: 
#### fields:
* ArrayList\<KeyValuePair> fields:  all the key-value-pairs in the json object
#### methods:
 ***
 #### \<K> JsonObject set(String key, K value)
 sets a field of the object to a value.
##### Parameters:
* String key: the key to assign the value to
* K value: a value with a valid json data type
##### Returns:
* JsonObject: the object itself (can be used to chain these methods)
##### Example:
```java
import nl.klimdanick.Parser.Pson;
import nl.klimdanick.DataStructure.JsonObject;

public class Example{
	public static void main(String[] args) {
		//                                    Key   | Value (String)    Key  | Value (int)
		JsonObject obj = new JsonObject().set("name", "klimdanick").set("age", 20);
		//														   ^  chaining set methods 
		System.out.println(obj);
	}
}
```
***
 #### Object get(String key)  | [getInt(), getString(), getBoolean(), getDouble(), getArray(), getObject()]
 returns the value assigned to the given key
##### Parameters:
* String key: the key to get the assigned value of
##### Returns:
* Object: the value assigned to the given key
\* can also be another type if a type specific method is used (e.g. getInt())
##### Example:
```java
import nl.klimdanick.DataStructure.JsonObject;

public class Example{
	public static void main(String[] args) {
		JsonObject obj = new JsonObject().set("name", "klimdanick").set("age", 20);

		System.out.println(obj.get("name"));   // return Object (not recommended)
		System.out.println(obj.getInt("age")); // returns integer (recommended)
	}
}
```
***
 #### String toString()
converts the jsonObject to a json String.
##### Returns:
* String: the json string
##### Example:
```java
import nl.klimdanick.DataStructure.JsonObject;

public class Example{
	public static void main(String[] args) {
		JsonObject obj = new JsonObject().set("name", "klimdanick").set("age", 20);
		
		String jsonString = obj.toString();
		System.out.println(obj);   // toString() automaticly called in println
	}
}
```
*** 
### class JsonArray extends ArrayList
a dynamic array that can be used as an jsonArray
#### methods:
 ***
 #### JsonArray addItem(Object o)
add an item to the jsonArray
##### Parameters:
* Object o: the item to add to the array
##### Returns:
* JsonArray: the array itself (can be used to chain these methods)
##### Example:
```java
import nl.klimdanick.Parser.Pson;
import nl.klimdanick.DataStructure.JsonArray;

public class Example{
	public static void main(String[] args) {
		//                                 Value (String)  | Value (int)
		JsonArray data = new JsonObject().add("klimdanick").add(20);
		//												   ^  chaining add methods 
		System.out.println(data);
	}
}
```
***
 #### String toString()
converts the jsonArray to a json String.
##### Returns:
* String: the json string
##### Example:
```java
import nl.klimdanick.DataStructure.JsonArray;

public class Example{
	public static void main(String[] args) {
		JsonArray data = new JsonObject().add("klimdanick").add(20);
		
		String jsonString = data.toString();
		System.out.println(data);   // toString() automaticly called in println
	}
}
```
***
 #### public int getInt(int i) | [getInt(), getString(), getBoolean(), getDouble(), getArray(), getObject()]
 returns the value at the position of the index
##### Parameters:
* int i: the index to retrieve the value from
##### Returns:
* int: the value at positon i
\* can also be another type if a type specific method is used (e.g. getString())
##### Example:
```java
import nl.klimdanick.DataStructure.JsonArray;

public class Example{
	public static void main(String[] args) {
		JsonArray data = new JsonObject().add("klimdanick").add(20);

		System.out.println(data.getString(0));
		System.out.println(data.getInt(1));
	}
}
```
*** 
### class KeyValuePair \<T>
a json key-value pair.
***
#### Fields
* String key
* T value
***
#### methods:
#### KeyValuePair(String key, T value)
the constructor of a key-value pair.
##### Parameters:
* String key: the key of the pair
* T value: the value of the pair
##### Example:
```java
import nl.klimdanick.DataStructure.JsonObject;
import nl.klimdanick.DataStructure.KeyValuePair;

public class Example{
	public static void main(String[] args) {
		JsonArray data = new JsonObject();
		data.fields.add(new KeyValuePair("name", "klimdanick"));
	}
}
```
***
#### String toString()
converts the key-value pair to a json string
##### returns:
* String: the json string
##### Example:
```java
import nl.klimdanick.DataStructure.KeyValuePair;

public class Example{
	public static void main(String[] args) {
		String jsonString = new KeyValuePair("name", "klimdanick").toString();
		// ^ returns: "name": "klimdanick"
	}
}
```
***