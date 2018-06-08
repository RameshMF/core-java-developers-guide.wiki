# Guide to Set Interface and it's LinkedHashSet Implementation
In this guide, we see the Implementation of `LinkedHashSet` class using examples.

## What will we learn?

* Overview of LinkedHashSet class

* Hierarchy of LinkedHashSet class

* Demonstrate LinkedHashSet Implementation with examples

## Overview of LinkedHashSet class
Java `LinkedHashSet` class is a `Hash table` and Linked list implementation of the `Set` interface. It inherits `HashSet` class and implements `Set` interface.

**The important points about Java LinkedHashSet class are:**

* Contains unique elements only like HashSet.
* Provides all optional set operations, and permits null elements.
* Maintains insertion order.
* Hierarchy of LinkedHashSet class
* The LinkedHashSet class extends HashSet class which implements Set interface. The Set interface inherits Collection and Iterable interfaces in hierarchical order.

diagram here

## Demonstrate LinkedHashSet Implementation with examples
```java
package com.ramesh.corejava.devguide.classestypes.set;

import java.util.Iterator;
import java.util.LinkedHashSet;
import java.util.Set;

public class SetInterfaceLinkedHashSetImpl {
	public static void main(String[] args) {
		linkedHashSetDemo();
	}

	private static void linkedHashSetDemo() {
		Set<String> set = new LinkedHashSet<>();
		set.add("element 1");
		set.add("element 2");
		set.add("element 3");
		set.add("element 4");
		Iterator<String> iterator = set.iterator();
		while (iterator.hasNext()) {
			String str = iterator.next();
			System.out.println("LinkedHashSet does maintain " 
			+ " insertion order ---" + str);
		}

		// loop using java 8
		set.forEach(str -> System.out.println("LinkedHashSet does "
		+ " maintain insertion order ---" + str));
	}
}
```
Output :
```
LinkedHashSet does maintain  insertion order ---element 1
LinkedHashSet does maintain  insertion order ---element 2
LinkedHashSet does maintain  insertion order ---element 3
LinkedHashSet does maintain  insertion order ---element 4
LinkedHashSet does  maintain insertion order ---element 1
LinkedHashSet does  maintain insertion order ---element 2
LinkedHashSet does  maintain insertion order ---element 3
LinkedHashSet does  maintain insertion order ---element 4
```