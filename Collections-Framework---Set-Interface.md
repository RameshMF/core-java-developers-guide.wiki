## Set interface Overview
* The Set interface contains only methods inherited from _Collection_ interface and adds the restriction that duplicate elements are prohibited.
* Set contains only unique elements. It does not allow duplicates.
* Set can contain only one null element.
* Random access of elements is not possible because it don't have _get()_ API.
* Set also adds a stronger contract on the behavior of the **equals** and _hashCode_ operations, allowing _Set_ instances to be compared meaningfully even if their implementation types differ. Two Set instances are equal if they contain the same elements.
* As implied by its name, this interface models the mathematical set abstraction.
* Set does not guarantee an insertion order.

## Set Interface Methods
* _boolean add(E e)_ - Adds the specified element to this set if it is not already present (optional operation).
* _boolean addAll(Collection<? extends E> c)_ - Adds all of the elements in the specified collection to this set if they're not already present (optional operation).
* _void clear() _- Removes all of the elements from this set (optional operation).
* _boolean contains(Object o)_ - Returns true if this set contains the specified element.
* _boolean containsAll(Collection<?> c)_ - Returns true if this set contains all of the elements of the specified collection.
* _boolean equals(Object o)_ - Compares the specified object with this set for equality.
* _int hashCode()_ - Returns the hash code value for this set.
* _boolean isEmpty()_ - Returns true if this set contains no elements.
* _Iterator<E> iterator()_ - Returns an iterator over the elements in this set.
* _boolean remove(Object o)_ - Removes the specified element from this set if it is present (optional operation).
* _boolean removeAll(Collection<?> c)_ - Removes from this set all of its elements that are contained in the specified collection (optional operation).
* _boolean retainAll(Collection<?> c)_ - Retains only the elements in this set that are contained in the specified collection (optional operation).
* _int size()_ - Returns the number of elements in this set (its cardinality).
* _default Spliterator<E>	spliterator()_ - Creates a Spliterator over the elements in this set.
* _Object[] toArray() _- Returns an array containing all of the elements in this set.
* _<T> T[] toArray(T[] a)_ - Returns an array containing all of the elements in this set; the runtime type of the returned array is that of the specified array.

Let's create simple example Set interface using HashSet implementation class.

## Set Interface Simple Example
```java
import java.util.HashSet;

import java.util.Set;

public class CreateHashSetExample {
    public static void main(String[] args) {
        // Creating a HashSet
    	Set<String> daysOfWeek = new HashSet<>();

        // Adding new elements to the HashSet
        daysOfWeek.add("Monday");
        daysOfWeek.add("Tuesday");
        daysOfWeek.add("Wednesday");
        daysOfWeek.add("Thursday");
        daysOfWeek.add("Friday");
        daysOfWeek.add("Saturday");
        daysOfWeek.add("Sunday");

        // Adding duplicate elements will be ignored
        daysOfWeek.add("Monday");
        System.out.println(daysOfWeek);
    }
}
```
Output:
```
[Monday, Thursday, Friday, Sunday, Wednesday, Tuesday, Saturday]
```
## Set Interface Implementations

The Java platform contains three general-purpose Set implementations: _HashSet_, _TreeSet_, and _LinkedHashSet_. 

* _HashSet_, which stores its elements in a hash table, is the best-performing implementation; however it makes no guarantees concerning the order of iteration. 
* _TreeSet_, which stores its elements in a red-black tree, orders its elements based on their values; it is substantially slower than HashSet. 

* _LinkedHashSet_, which is implemented as a hash table with a linked list running through it, orders its elements based on the order in which they were inserted into the set (insertion-order). 

Let's demonstrate Set interface API with all these three implementation. There separate post for each Set Interface implementations.

### HashSet Implementation Class
In this implementation, we will learn _Set_ Interface APIs using _HashSet_ Implementation Class.
1. Set interface Overview
2. HashSet class Overview
3. Create a HashSet and Adding new Elements Example
* _add() method_
* _addAll() method_
* _HashSet remove API's with Example_
* _remove(Object o)_
* _removeAll(Collection<?> c)_
* _removeIf(Predicate<? super Integer> filter)_
* _clear()_
4. Demonstration of How the Set contains duplicates and null values?
5. HashSet Bulk Operations API's with Examples
* _addAll()_
* _retainAll()_
* _containsAll()_
* _removeAll()_
6. Iterating over a HashSet
* _iterator()_
* _Advance for() loop_
* _forEachRemaining()_
* _forEach()_
7. HashSet with User-defined objects
8. How to make HashSet thread safe?

### LinkedHashSet Implementation Class
In this implementation, we will learn _Set_ Interface APIs with examples using _LinkedHashSet_ Implementation Class.
1. Overview of LinkedHashSet class
1. Create LinkedHashSet Example
1. LinkedHashSet Insertion Order Example
1. LinkedHashSet remove API's with Example
1. Iterating over a LinkedHashSet
1. LinkedHashSet with User-defined objects
1. How to make LinkedHashSet thread safe?

### TreeSet Implementation Class
In this implementation, we will learn _Set_ Interface APIs with examples using _TreeSet_ Implementation Class.
1. Overview of TreeSet Class
1. Create TreeSet Example
1. TreeSet with a custom comparator (Case Insensitive Order)
1. TreeSet with a custom Comparator Example(Descending order)
1. Accessing the elements of a TreeSet
1. Removing elements from a TreeSet