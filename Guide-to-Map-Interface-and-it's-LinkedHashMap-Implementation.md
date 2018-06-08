In this guide, we see the Implementation of `LinkedHashMap` class using examples.

## What will we learn?

* Overview of LinkedHashMap  class

* Hierarchy of LinkedHashMap class

* Demonstrate LinkedHashMap Implementation with examples

## Overview of LinkedHashMap  class
Java `LinkedHashMap` class is `Hash table` and Linked list implementation of the `Map` interface, with predictable iteration order. It inherits `HashMap` class and implements the `Map` interface.

**The important points about Java LinkedHashMap class are:**

* A LinkedHashMap contains values based on the key.
* It contains only unique elements.
* It may have one null key and multiple null values.
* It is same as HashMap instead maintains insertion order.
### LinkedHashMap class declaration
Let's see the declaration for `java.util.LinkedHashMap` class.

## Hierarchy of LinkedList class
Diagram here

## Demonstrate LinkedHashMap Implementation with examples
```java
public class MapInterfaceLinkedHashMapImpl {

	public static void main(String[] args) {
		linkedHashMap();
	}

	// Maintain insertion order.
	private static void linkedHashMap() {
		// Constructs an empty insertion-ordered LinkedHashMap instance with the
		// default
		// initial capacity (16) and load factor (0.75).
		Map<String, String> linkedHahMap = new LinkedHashMap<>();
		linkedHahMap.put("key1", "value1");
		linkedHahMap.put("key3", "value3");
		linkedHahMap.put("key2", "value2");
		linkedHahMap.put("key0", "value0");

		// loop linkedHahMap using java 8 forEach method
		linkedHahMap.forEach((k, v) -> {
			System.out.println(k);
			System.out.println(v);
		});

		// loop linkedHahMap using before java 8 forEach method
		for (Entry pair : linkedHahMap.entrySet()) {
			System.out.println(pair.getKey());
			System.out.println(pair.getValue());
		}
	}
}
```
Output:
```
key1
value1
key3
value3
key2
value2
key0
value0
key1
value1
key3
value3
key2
value2
key0
value0
```