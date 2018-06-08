In this guide, we see the Implementation of `TreeMap` class using examples.

## What will we learn?

* Overview of TreeMap class

* Hierarchy of TreeMap class

* Demonstrate TreeMap Implementation with examples

## Overview of TreeMap class
Java TreeMap class implements the Map interface by using a tree. It provides an efficient means of storing key/value pairs in sorted order.

**The important points about Java TreeMap class are:**

* A TreeMap contains values based on the key. It implements the NavigableMap interface and extends AbstractMap class.
* It contains only unique elements.
* It cannot have null key but can have multiple null values.
* It is same as HashMap instead maintains ascending order.
## Hierarchy of TreeMap class

diagram here

## Demonstrate TreeMap Implementation with examples
In this example, the elements are sorted in natural ordering.
```java
public class MapInterfaceTreeSetImpl {
	public static void main(String[] args) {
		treeMapDemo();
	}

	// maintain keys in ascending order.
	private static void treeMapDemo() {
		// Constructs a new, empty tree map, using the natural ordering of its
		// keys
		Map<String, String> treeMap = new TreeMap<>();
		treeMap.put("key1", "value1");
		treeMap.put("key3", "value3");
		treeMap.put("key2", "value2");
		treeMap.put("key0", "value0");

		// loop linkedHahMap using java 8 forEach method
		treeMap.forEach((k, v) -> {
			System.out.println(k);
			System.out.println(v);
		});

		// loop linkedHahMap using before java 8 forEach method
		for (Entry pair : treeMap.entrySet()) {
			System.out.println(pair.getKey());
			System.out.println(pair.getValue());
		}

	}
}
```
Output:
```
key0
value0
key1
value1
key2
value2
key3
value3
```