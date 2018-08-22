A Queue is a collection for holding elements prior to processing. Besides basic Collection operations, queues provide additional insertion, removal, and inspection operations. 
## The Queue interface Source Code
The Queue interface source code in Java Library:
```java
public interface Queue<E> extends Collection<E> {
    E element();
    boolean offer(E e);
    E peek();
    E poll();
    E remove();
}
```
## The Queue interface Methods
Each Queue method exists in two forms: 
1.  These methods throws an exception if the operation fails.
* _boolean	add(E e)_ - Inserts the specified element into this queue if it is possible to do so immediately without violating capacity restrictions, returning true upon success and throwing an IllegalStateException if no space is currently available.
* _E	element()_ - Retrieves, but does not remove, the head of this queue.
* _E	remove()_ - Retrieves and removes the head of this queue.
2.  These methods returns a special value if the operation fails (either null or false, depending on the operation).
* _boolean	offer(E e)_ - Inserts the specified element into this queue if it is possible to do so immediately without violating capacity restrictions.
* _E	peek()_ - Retrieves, but does not remove, the head of this queue, or returns null if this queue is empty.
* _E	poll()_ - Retrieves and removes the head of this queue, or returns null if this queue is empty.



