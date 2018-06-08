# Guide to List Interface and it's LinkedList Implementation
In this guide, we see the Implementation of LinkedList class using examples.

## What will we learn?

* Overview of `LinkedList` class

* Hierarchy of `LinkedList` class

* Demonstrate `LinkedList` Implementation with examples

* Difference between `ArrayList` and `LinkedList`

## Overview of LinkedList class
Java `LinkedList` class uses doubly linked list to store the elements. It provides a linked-list data structure. It inherits the `AbstractList` class and implements `List` and `Deque` interfaces.

**The important points about Java LinkedList are:**

* Java `LinkedList` class can contain duplicate elements.
* Java `LinkedList` class maintains insertion order.
* Java `LinkedList` class is non synchronized.
* In Java `LinkedList` class, manipulation is fast because no shifting needs to be occurred.
* Java `LinkedList` class can be used as list, stack or queue.

### Hierarchy of LinkedList class

As shown in above diagram, Java `LinkedList` class extends `AbstractSequentialList` class and implements `List` and `Deque` interfaces.

diagram here

## Demonstrate LinkedList Implementation with examples
```java
public class ListInterfaceLinkedListImpl {

	public static void main(String[] args) {
		List<Customer> listOfCustomer = new LinkedList<>();
		listOfCustomer.add(new Customer(100, "ramesh"));
		listOfCustomer.add(new Customer(101, "A"));
		listOfCustomer.add(new Customer(102, "B"));
		listOfCustomer.add(new Customer(103, "C"));
		listOfCustomer.forEach( customer -> {
			System.out.println(customer.getId());
			System.out.println(customer.getName());
		});
		
	}
	
	
}

class Customer{
	private int id;
	private String name;
	public Customer(int id, String name) {
		super();
		this.id = id;
		this.name = name;
	}
	public int getId() {
		return id;
	}
	public void setId(int id) {
		this.id = id;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
}
```