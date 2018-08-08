## Overview of List Interface
* Elements of the lists are ordered using Zero based index.
* You can access the elements of lists using an integer index - get() API
* An ordered collection (also known as a sequence). It guarantees insertion order.
* The user of this interface has precise control over where in the list each element is inserted.
* It guarantees insertion order so a user can access elements by their integer index (position in the list), and search for elements in the list.
* A list may contain multiple null elements.

## _List_ Interface Simple Example
```java
import java.util.ArrayList;
import java.util.List;

public class CreateArrayListExample {

    public static void main(String[] args) {
        // Creating an ArrayList of String using
    	List<String> animals = new ArrayList<>();
        // Adding new elements to the ArrayList
        animals.add("Lion");
        animals.add("Tiger");
        animals.add("Cat");
        animals.add("Dog");
        System.out.println(animals);
    }
}
```
Output:
```
[Lion, Tiger, Cat, Dog]
```
## List Interface Hierarchy Diagram
Diagram
List interface extends Collection interface. So, All 15 methods of Collection interface are inherited to List interface. Along with these methods, another 9 methods are included in the List interface to support the properties of lists. 
## List Interface APIs/Methods
Diagram

## List Interface Implementations
The Java platform contains two general-purpose List implementations.
* _ArrayList_ , which is usually the better-performing implementation.
* _LinkedList_ which offers better performance under certain circumstances.

We learn List interface with these implementation class with examples. There separate post for each List Interface implementations and you will learn below topics in each implementation class.

### ArrayList Implementation Class

1. List interface Overview
1. ArrayList class Overview
1. Demonstrate with an example how the List contains duplicates and null values?
1. List positional access and search operations
1. How to search elements in List?
1. How to perform range view operations in List?
1. How to perform bulk operations using List?
1. Iterating over an ArrayList
1. Traverse the list in either direction using ListIterator interface
1. Creating an ArrayList from another collection
1. Removing elements from an ArrayList

### LinkedList Implementation Class
1. Overview of LinkedList class
1. Add elements LinkedList API's with Examples
* add(String element)
* add(int index, String element)
* addFirst(String e)
* addLast(String e)
* addAll(Collection<? extends String> c)

3. Remove elements LinkedList API's with Examples
* removeFirst()
* removeLast()
* remove(Object o)
* removeIf(Predicate<? super String> filter)
* clear()
4. Retrieve elements LinkedList API's with Examples
* getFirst()
* getLast()
* get(int index)

5. Search elements LinkedList API's with Examples
* contains(Object o)
* indexOf(Object o)
* lastIndexOf(Object o)
6. Iterate LinkedList using Java 8 forEach() method
* forEach(Consumer<? super String> action)
* Iterator<String> java.util.AbstractSequentialList.iterator()
7. Difference between ArrayList and LinkedList