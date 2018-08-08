## Overview of SortedMap Interface
A _SortedMap_ is a Map that maintains its entries in ascending order, sorted according to the keys natural ordering, or according to a [Comparator](http://www.javaguides.net/2018/07/guide-to-comparator-interface.html) provided at the time of the SortedMap creation.

The SortedMap interface provides operations for normal Map operations and for the following:

* _Range view_ — performs arbitrary range operations on the sorted map
* _Endpoints_ — returns the first or the last key in the sorted map
* _Comparator access_ — returns the Comparator, if any, used to sort the map

The following interface is the Map analog of SortedSet.
```java
public interface SortedMap<K, V> extends Map<K, V>{
    Comparator<? super K> comparator();
    SortedMap<K, V> subMap(K fromKey, K toKey);
    SortedMap<K, V> headMap(K toKey);
    SortedMap<K, V> tailMap(K fromKey);
    K firstKey();
    K lastKey();
}
```
## SortedMap Interface Example

This example demonstrates the few API of SortedMap Interface using TreeSet implementation class.
* _firstKey()_
* _lastKey()_
* _tailMap(String fromKey)_
* _.headMap(String toKey)_
```java
import java.util.SortedMap;

import java.util.TreeMap;

public class CreateTreeMapExample {
    public static void main(String[] args) {
        // Creating a TreeMap
    	SortedMap<String, String> fileExtensions  = new TreeMap<>();

        // Adding new key-value pairs to a TreeMap
        fileExtensions.put("python", ".py");
        fileExtensions.put("c++", ".cpp");
        fileExtensions.put("kotlin", ".kt");
        fileExtensions.put("golang", ".go");
        fileExtensions.put("java", ".java");

        // Printing the TreeMap (Output will be sorted based on keys)
        System.out.println(fileExtensions);
        
        System.out.println("First Kay :" + fileExtensions.firstKey());
        
        System.out.println("Last Kay :" + fileExtensions.lastKey());
        
        SortedMap<String, String> sortedMap = fileExtensions.tailMap("java");
        System.out.println("tailMap : " + sortedMap);
        
        sortedMap = fileExtensions.headMap("java");
        System.out.println("headMap : " + sortedMap);
    }
}
```
Output:
```
{c++=.cpp, golang=.go, java=.java, kotlin=.kt, python=.py}
First Kay :c++
Last Kay :python
tailMap : {java=.java, kotlin=.kt, python=.py}
headMap : {c++=.cpp, golang=.go}
```
## SortedMap Interface Hierarchy Diagram
diagram here
## SortedMap Interface APIs/Methods
* _Comparator<? super K>	comparator()_ - Returns the comparator used to order the keys in this map, or null if this map uses the natural ordering of its keys.
* _Set<Map.Entry<K,V>>	entrySet()_ - Returns a Set view of the mappings contained in this map.
* _K	firstKey()_ - Returns the first (lowest) key currently in this map.
* _SortedMap<K,V>	headMap(K toKey)_ - Returns a view of the portion of this map whose keys are strictly less than toKey.
* _Set<K>	keySet()_ - Returns a Set view of the keys contained in this map.
* _K	lastKey()_ - Returns the last (highest) key currently in this map.
* _SortedMap<K,V>	subMap(K fromKey, K toKey)_ - Returns a view of the portion of this map whose keys range from fromKey, inclusive, to toKey, exclusive.
* _SortedMap<K,V>	tailMap(K fromKey)_ - Returns a view of the portion of this map whose keys are greater than or equal to fromKey.
* _Collection<V>	values()_ - Returns a Collection view of the values contained in this map.

## SortedMap Interface Implementations

SortedMap interface extends Map interface so it inherits all the methods and properties of it. The SortedMap interface can be implemented using all the Map Interface Implementations.

We learn SortedMap interface with TreeMap implementation class with examples. There separate post for TreeMap implementation class.

### TreeMap Implementation Class
1. Overview of TreeMap class
1. Create TreeMap Example
1. TreeMap Sorting Order Example(Ascending Order)
1. TreeMap with a custom Comparator (Descending Order)
1. Accessing the entries of a TreeMap