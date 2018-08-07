## Collection Interface Overview
Collection Interface is root interface in the collection hierarchy. A Collection represents a group of objects known as its elements. List, Queue and Set are all sub interfaces of Collection interface. JDK does not provide any direct implementations of this interface. But, JDK provides direct implementations of it’s sub interfaces.

Collection interface extends _Iterable_ interface which is a member of _java.lang_ package. _Iterable_ interface has only one method called _iterator()_. It returns an Iterator object, using that object you can iterate over the elements of Collection. Here is the class diagram of Collection interface.

## Collection Interface Simple Example

Example: Let's say Collection<String> c, which may be a List, a Set, or another kind of Collection. This idiom creates a new ArrayList (an implementation of the List interface), initially containing all the elements in c.

```java
import java.util.ArrayList;
import java.util.Collection;

public class CreateCollectionInterfaceExample {

    public static void main(String[] args) {
        // Creating an ArrayList of String using 
    	Collection<String> animals = new ArrayList<>();
        // Adding new elements to the ArrayList
        animals.add("Lion");
        animals.add("Tiger");
        animals.add("Cat");
        animals.add("Dog");
        System.out.println(animals);
        
        String[] arrayOfAnimals = new String[4];
        System.out.println(arrayOfAnimals.length);
        arrayOfAnimals[0] = "Lion";
        arrayOfAnimals[1] = "Tiger";
        arrayOfAnimals[2] = "Cat";
        arrayOfAnimals[3] = "Dog";
        for (String string : arrayOfAnimals) {
        	System.out.println(string);
	}
        
    }
}
```
##  Collection Interface Methods/APIs
* _boolean add(E e)_ - Ensures that this collection contains the specified element (optional operation).
* _boolean addAll(Collection<? extends E> c)_ - Adds all of the elements in the specified collection to this collection (optional operation).
* _void	clear()_- Removes all of the elements from this collection (optional operation).
* _boolean contains(Object o)_- Returns true if this collection contains the specified element.
* _boolean containsAll(Collection<?> c)_- Returns true if this collection contains all of the elements in the specified collection.
* _boolean equals(Object o)_- Compares the specified object with this collection for equality.
* _int	hashCode()_ - Returns the hash code value for this collection.
* _boolean isEmpty()_ - Returns true if this collection contains no elements.
* _Iterator<E> iterator()_- Returns an iterator over the elements in this collection.
* _default Stream<E> parallelStream()_- Returns a possibly parallel Stream with this collection as its source.
* _boolean remove(Object o)_- Removes a single instance of the specified element from this collection, if it is present (optional operation).
* _boolean removeAll(Collection<?> c)_- Removes all of this collection's elements that are also contained in the specified collection (optional operation).
* _default boolean removeIf(Predicate<? super E> filter)_- Removes all of the elements of this collection that satisfy the given predicate.
* _boolean retainAll(Collection<?> c)_- Retains only the elements in this collection that are contained in the specified collection (optional operation).
* _int size()_ - Returns the number of elements in this collection.
* _default Spliterator<E> spliterator()_ - Creates a Spliterator over the elements in this collection.
* _default Stream<E> stream()_ -  Returns a sequential Stream with this collection as its source.
* _Object[] toArray()_ - Returns an array containing all of the elements in this collection.
* _<T> T[] toArray(T[] a)_ - Returns an array containing all of the elements in this collection; the runtime type of the returned array is that of the specified array.

1. The Collection interface perform basic operations, such as int size(), boolean isEmpty(), boolean contains(Object element), boolean add(E element), boolean remove(Object element), and Iterator<E> iterator().

1. It also contains methods that operate on entire collections, such as boolean containsAll(Collection<?> c), boolean addAll(Collection<? extends E> c), boolean removeAll(Collection<?> c), boolean retainAll(Collection<?> c), and void clear().

1. Additional methods for array operations (such as Object[] toArray() and <T> T[] toArray(T[] a) exist as well.

In JDK 8 and later, the Collection interface also exposes methods Stream<E> stream() and Stream<E> parallelStream(), for obtaining sequential or parallel streams from the underlying collection. (See the lesson entitled Aggregate Operations for more information about using streams.)



 
