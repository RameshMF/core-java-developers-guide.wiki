## Map interface Overview
* Map interface is a part of Java Collection Framework, but it doesn’t inherit Collection Interface.

* A map cannot contain duplicate keys: Each key can map to at most one value. It models the mathematical function abstraction.

* Each key at most must be associated with one value.

* Each key-value pairs of the map are stored as Map.Entry objects. Map.Entry is an inner interface of Map interface.

* The Java platform contains three general-purpose Map implementations: _HashMap, TreeMap, and LinkedHashMap_.

* Order of elements in map is implementation dependent. HashMap doesn’t maintain any order of elements. LinkedHashMap maintains insertion order of elements. Where as TreeMap places the elements according to supplied Comparator.

* The Map interface provides three methods, which allows map’s contents to be viewed as a set of keys (keySet() method), collection of values (values() method), or set of key-value mappings (entrySet() method).

## Map Interface Simple Example
Let's create a simple example to demonstrate Map interface with one of it's implementation class - HashMap.
```java
import java.util.HashMap;
import java.util.Map;

public class CreateHashMapExample {
    public static void main(String[] args) {
        // Creating a HashMap
    	Map<String, Integer> numberMapping = new HashMap<>();

        // Adding key-value pairs to a HashMap
        numberMapping.put("One", 1);
        numberMapping.put("Two", 2);
        numberMapping.put("Three", 3);

        // Add a new key-value pair only if the key does not exist in the HashMap, or is mapped to `null`
        numberMapping.putIfAbsent("Four", 4);

        System.out.println(numberMapping);
    }
}
```
Output:
```
{One=1, Four=4, Two=2, Three=3}
```

## Map Interface Hierarchy Diagram
Diagram

## Map Interface APIs/Methods
Diagramv

## Map Interface Implementations
The Java platform contains three general-purpose Map implementations: 
_HashMap_
_TreeMap_
_LinkedHashMap_
We learn Map interface with these implementation classes with examples. There separate post for each Map Interface implementations and you will learn below topics in each implementation class.
### HashMap Implementation Class
1. _Map interface Overview_
2. _HashMap class Overview_
3. _Creating a HashMap and Adding key-value pairs to it_
* _put(String key, Integer value)_
* _putIfAbsent(String key, Integer value)_
4. _HashMap API's for accessing keys and modifying their associated value_
* _isEmpty()_
* _size()_
* _containsKey(Object key)_
* _containsValue(Object value)_
* _get(Object key)_
5. _HashMap remove API's with Examples_
* _remove(Object key)_
* _remove(Object key, Object value)_
6. _HashMap demonstration for null keys and null values_
7. _How to perform range view operations in Map?_
* _keySet()_
* _values()_
* _entrySet()_
8. _Different ways to iterate over Map_
9. _How to store multiple values in Map?_
10. _Java 8 forEach() method with Map_
11. _Synchronizing Access to Java HashMap_

### LinkedHashMap Implementation Class

1. Overview of LinkedHashMap class
2. Creating and Initializing a LinkedHashMap
* put(String key, Integer value)
* putIfAbsent(String key, Integer value)

3. LinkedHashMap API's for accessing keys and modifying their associated value
* isEmpty()
* size()
* containsKey(Object key)
* containsValue(Object value)
* get(Object key)

4. HashMap remove API's with Examples
* remove(Object key)
* remove(Object key, Object value)

5. Iterating over a LinkedHashMap
* Iterate over a LinkedHashMap using Java 8 forEach and lambda expression.
* Iterate over a LinkedHashMap’s entrySet using Java 8 forEach and lambda expression.
* Iterate over a LinkedHashMap’s entrySet using iterator().
* Iterate over a LinkedHashMap’s entrySet using iterator() and Java 8 forEachRemaining() method.

6. LinkedHashMap Maintain Insertion Order Example

### TreeMap Implementation Class

1. Overview of TreeMap class
1. Create TreeMap Example
1. TreeMap Sorting Order Example(Ascending Order)
1. TreeMap with a custom Comparator (Descending Order)
1. Accessing the entries of a TreeMap