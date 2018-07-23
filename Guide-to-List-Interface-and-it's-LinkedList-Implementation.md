# Guide to List Interface and it's LinkedList Implementation
In this guide, we see the Implementation of LinkedList class using examples.

## What will we learn?

* Overview of LinkedList class

* LinkedList Implementation with examples

* 

* Difference between ArrayList and LinkedList

## Overview of LinkedList class
Java LinkedList class uses doubly linked list to store the elements. It provides a linked-list data structure. It inherits the AbstractList class and implements List and Deque interfaces.

**The important points about Java LinkedList are:**

* Java LinkedList class can contain duplicate elements.
* Java LinkedList class maintains insertion order.
* In Java LinkedList class, manipulation is fast because no shifting needs to be occurred.
* The LinkedList class implements Queue and Deque interfaces. Therefore, It can also be used as a Queue, Deque or Stack.
* Java LinkedList is not thread-safe. You must explicitly synchronize concurrent modifications to the LinkedList in a multi-threaded environment.

## Create LinkedList Examples
1. Creating a LinkedList
```java
LinkedList<String> linkedList = new LinkedList<>();
```
Adding new elements to the end of the LinkedList using add() method.
```java
LinkedList<String> linkedList = new LinkedList<>();
linkedList.add("A");
linkedList.add("B");
linkedList.add("C");
```
Adding an element at the specified position in the LinkedList
```java
LinkedList<String> linkedList = new LinkedList<>();
linkedList.add("A");
linkedList.add("B");
linkedList.add("C");
linkedList.add(3, "L");
System.out.println("After add(3, \"D\") : " + linkedList);
```
Adding an element at the beginning of the LinkedList
```java
LinkedList<String> linkedList = new LinkedList<>();
linkedList.addFirst("R");
````
Adding an element at the end of the LinkedList (This method is equivalent to the add() method)
```java
LinkedList<String> linkedList = new LinkedList<>();
linkedList.add("A");
linkedList.add("B");
linkedList.add("C");
linkedList.add(3, "L");
linkedList.addLast("J");
System.out.println("After addLast(\"F\") : " + linkedList);
```
Adding all the elements from an existing collection to the end of the LinkedList
```
List<String> secondList= new ArrayList<>();
secondList.add("Jesse");
secondList.add("Walt");
linkedList.addAll(secondList);
System.out.println("After addAll(secondList) : " + linkedList);
```

## LinkedList Implementation with Examples
Let's create an example to list number of customers and maintain the insertion order.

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
```
```java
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