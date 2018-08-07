## Set interface Overview
* The Set interface contains only methods inherited from Collection interface and adds the restriction that duplicate elements are prohibited.
* A Set that contains no duplicate elements. More formally, sets contain no pair of elements e1 and e2 such that e1.equals(e2), and at most one null element.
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

