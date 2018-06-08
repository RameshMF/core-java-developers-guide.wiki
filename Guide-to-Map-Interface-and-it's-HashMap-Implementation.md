# Guide to Map Interface and it's HashMap Implementation
In this guide, we’re going to take a look at `HashMap` class from Java Collections Framework.

In this guide, JDK 8 features are used to loop over the map.

## What will we learn?

* Map interface Overview 
* HashMap class Overview
* HashMap demonstration for null keys and null values
* How to perform range view operations in Map?
* Two ways to iterate Map
* How to store multiple values in Map?
* Java 8 forEach() method with Map
## Map interface Overview
1. A Map is an object that maps keys to values. Each key and value pair is known as an entry. Map contains only unique keys.
2. A map cannot contain duplicate keys: Each key can map to at most one value. It models the mathematical function abstraction.
The Java platform contains three general-purpose Map implementations: HashMap, TreeMap, and LinkedHashMap.

In this guide, we will focus on the implementation of `HashMap` class.

## HashMap class Overview
Java HashMap class implements the map interface by using a hashtable. It inherits AbstractMap class and implements Map interface.

The important points about Java `HashMap` class are:

* A HashMap contains values based on the key.
* It contains only unique elements.
* It may have one null key and multiple null values.
* It maintains no order.
### Hierarchy of HashMap class
As shown in the above figure, HashMap class extends AbstractMap class and implements Map interface.

## HashMap demonstration for null keys and null values
```java
// HashMap demonstration for null keys and null values
private static void nullKeyValueDemo() {
	Map<String, String> map = new HashMap<>();
	map.put(null, null);
	map.put(null, null);

	// iterate map using java 8 forEach method
	map.forEach((k, v) -> {
		System.out.println(k);
		System.out.println(v);
	});

	for (Entry<String, String> entry : map.entrySet()) {
		System.out.println(entry.getKey());
		System.out.println(entry.getValue());
	}
}

// HashMap demonstration for duplicate keys
private static void duplicateKeyDemo() {
	Map<String, String> map = new HashMap<>();
	map.put("key1", "value1");
	map.put("key1", "value2");

	// iterate map using java 8 forEach method
	map.forEach((k, v) -> {
		System.out.println(k);
		System.out.println(v);
	});

	for (Entry<String, String> entry : map.entrySet()) {
		System.out.println(entry.getKey());
		System.out.println(entry.getValue());
	}
}
```
## How to perform range view operations in Map?
The Collection view methods allow a Map to be viewed as a Collection in these three ways:

* keySet — the Set of keys contained in the Map.
* values — The Collection of values contained in the Map. This Collection is not a Set, because multiple keys can map to the same value.
* entrySet — the Set of key-value pairs contained in the Map. The Map interface provides a small nested interface called Map.Entry, the type of the elements in this Set.

```java
private static void collectionViewsDemo() {

	Map<String, String> map = new HashMap<>();
	map.put("key1", "value1");
	map.put("key2", "value2");
	map.put("key3", "value3");

	// Returns a Set view of the keys contained in this map
	Set<String> keys = map.keySet();

	// Returns a Collection view of the values contained in this map
	Collection<String> values = map.values();

	// Returns a Set view of the mappings contained in this map
	Set<Entry<String, String>> entry = map.entrySet();

	// iterate map using java 8 forEach method
	map.forEach((k, v) -> {
		System.out.println(k);
		System.out.println(v);
	});

	for (Entry<String, String> pair : entry) {
		System.out.println(pair.getKey());
		System.out.println(pair.getValue());
	}
}
```
## Two ways to iterate Map
```java
private static void iterateMap() {

	Map<String, String> map = new HashMap<>();
	map.put("key1", "value1");
	map.put("key2", "value2");
	map.put("key3", "value3");

	// Returns a Set view of the keys contained in this map
	Set<String> keys = map.keySet();
	// Returns a Collection view of the values contained in this map
	Collection<String> values = map.values();
	// Returns a Set view of the mappings contained in this map
	Set<Entry<String, String>> entry = map.entrySet();
	for (Entry<String, String> pair : entry) {
		System.out.println(pair.getKey());
		System.out.println(pair.getValue());
	}

	// iterate map using java 8 forEach method
	map.forEach((k, v) -> {
		System.out.println(k);
		System.out.println(v);
	});

}
```
## How to store multiple values in Map?
A multimap is like a Map but it can map each key to multiple values.

Let's create a list of objects and map with the key.
```java
private static void multmapDemo() {
	Map<String, List<String>> multimap = new HashMap<>();
	List<String> multiValueList = new ArrayList<>();
	multiValueList.add("value1");
	multiValueList.add("value2");
	multiValueList.add("value3");
	multimap.put("key1", multiValueList);
}
```
## Java 8 forEach() method with Map
Normal way to loop a Map.
```java
public static void forEachWithMap() {

	// Before Java 8, how to loop map
	final Map<Integer, Person> map = new HashMap<>();
	map.put(1, new Person(100, "Ramesh"));
	map.put(2, new Person(100, "Ram"));
	map.put(3, new Person(100, "Prakash"));
	map.put(4, new Person(100, "Amir"));
	map.put(5, new Person(100, "Sharuk"));

	for (final Entry<Integer, Person> entry : map.entrySet()) {
		System.out.println(entry.getKey());
		System.out.println(entry.getValue().getName());
	}
}
```
 In Java 8, you can loop a Map with forEach and lambda expression.
```java
public static void forEachWithMap() {

	// Before Java 8, how to loop map
	final Map<Integer, Person> map = new HashMap<>();
	map.put(1, new Person(100, "Ramesh"));
	map.put(2, new Person(100, "Ram"));
	map.put(3, new Person(100, "Prakash"));
	map.put(4, new Person(100, "Amir"));
	map.put(5, new Person(100, "Sharuk"));

	//  In Java 8, you can loop a Map with forEach + lambda expression.
	map.forEach((k,p) -> {
		System.out.println(k);
		System.out.println(p.getName());
	});
}
```