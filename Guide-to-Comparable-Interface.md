In this guide, we will see how to sort user-defined objects in ascending and descending order using `Comparable` Interface.

## What will we learn?

* Overview of `Comparable` Interface
* Sort user-defined objects in ascending order.
* Sort user-defined objects in descending order
* Sort String and Wrapper classes because these classes internally implement the `Comparable` interface
* More Examples
## Overview of Comparable Interface
Java `Comparable` interface is used to order the objects of user-defined class.

If the List consists of String elements, it will be sorted into alphabetical order. If it consists of Date elements, it will be sorted into chronological order. How does this happen? String and Date both implement the `Comparable` interface. `Comparable` implementations provide a natural ordering for a class, which allows objects of that class to be sorted automatically. 

The following table summarizes some of the more important Java platform classes that implement `Comparable`.
```java
Classes Implementing Comparable
Class	Natural Ordering
Byte	Signed numerical
Character	Unsigned numerical
Long	Signed numerical
Integer	Signed numerical
Short	Signed numerical
Double	Signed numerical
Float	Signed numerical
BigInteger	Signed numerical
BigDecimal	Signed numerical
Boolean	Boolean.FALSE < Boolean.TRUE
File	System-dependent lexicographic on path name
String	Lexicographic
Date	Chronological
CollationKey	Locale-specific lexicographic 
``` 

If you try to sort a list, the elements of which do not implement `Comparable`, `Collections.sort(list)` will throw a `ClassCastException`. Similarly, `Collections.sort(list, comparator)` will throw a `ClassCastException` if you try to sort a list whose elements cannot be compared to one another using the comparator. Elements that can be compared to one another are called mutually comparable. Although elements of different types may be mutually comparable, none of the classes listed here permit interclass comparison.

This is all you really need to know about the `Comparable` interface if you just want to sort lists of comparable elements or to create sorted collections of them. The next section will be of interest to you if you want to implement your own `Comparable` type.

### Writing Your Own Comparable Types
The `Comparable` interface consists of the following method.
```java
public interface Comparable<T> {
    public int compareTo(T o);
}
```
The `compareTo` method compares the receiving object with the specified object and returns a negative integer, 0, or a positive integer depending on whether the receiving object is less than, equal to, or greater than the specified object. If the specified object cannot be compared to the receiving object, the method throws a ClassCastException.

## Sort user-defined objects in ascending order
```java
public class Person implements Comparable<Person> {

	private int id;

	private String name;

	private int age;

	public Person(int id, String name, int age) {
		this.id = id;
		this.name = name;
		this.age = age;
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

	public int getAge() {
		return age;
	}

	public void setAge(int age) {
		this.age = age;
	}

	@Override
	public String toString() {
		return this.name;
	}

	@Override
	public int compareTo(Person otherPerson) {
		return (this.getAge() - otherPerson.getAge());
	}
}
public class PersonSorterInASC {

	public static void main(String[] args) {

		sortUserDefinedObjectsInAsc();
	}

	private static void sortUserDefinedObjectsInAsc(){
		List<Person> persons = new ArrayList<Person>();
		Person person1 = new Person(59, "John", 40);
		Person person12 = new Person(67, "Roger", 25);
		Person person13 = new Person(45, "Steven", 30);
		persons.add(person1);
		persons.add(person12);
		persons.add(person13);

		System.out.println("Before Sorting : " + persons);
		Collections.sort(persons);
		System.out.println("After Sorting : " + persons);
		
		Collections.sort(persons, Collections.reverseOrder());
		
		System.out.println(" Sort in decending order : " + persons);

	}
}
```
## Sort user-defined objects in descending order
The important part here is : 
```java
Collections.sort(persons, Collections.reverseOrder());
```
```java
public class PersonSorterInDESC {

	public static void main(String[] args) {
		sortUserDefinedObjectsinDesc();
	}
	
	private static void sortUserDefinedObjectsinDesc(){
		List<Person> persons = new ArrayList<Person>();
		Person person1 = new Person(59, "John", 40);
		Person person12 = new Person(67, "Roger", 25);
		Person person13 = new Person(45, "Steven", 30);
		persons.add(person1);
		persons.add(person12);
		persons.add(person13);

		System.out.println("Before Sorting : " + persons);
		Collections.sort(persons, Collections.reverseOrder());
		
		System.out.println(" Sort in decending order : " + persons);

	}
}
```
## Sort String and Wrapper classes
Let's see the soritng of String and Wrapper classes because these classes internally implement the Comparable interface.

### Sort String objects
```java
private static void sortStringobjects() {
		List<String> names = new ArrayList<>();
		names.add("ABC");
		names.add("ACB");
		names.add("PQR");
		names.add("CDQ");

		System.out.println("Before Sorting : " + names);
		Collections.sort(names);
		System.out.println("After Sorting : " + names);
	}
```
### Sort Wrapper Class objects
```java
private static void sortWrapperClassObjects() {
	List<Integer> names = new ArrayList<>();
	names.add(100);
	names.add(20);
	names.add(10);
	names.add(50);

	System.out.println("Before Sorting : " + names);
	Collections.sort(names);
	System.out.println("After Sorting : " + names);
}
```
## More Examples
The following class representing a person's name implements `Comparable`
```java
public class Name implements Comparable<Name> {
    private final String firstName, lastName;

    public Name(String firstName, String lastName) {
        if (firstName == null || lastName == null)
            throw new NullPointerException();
        this.firstName = firstName;
        this.lastName = lastName;
    }

    public String firstName() { return firstName; }
    public String lastName()  { return lastName;  }

    public boolean equals(Object o) {
        if (!(o instanceof Name))
            return false;
        Name n = (Name) o;
        return n.firstName.equals(firstName) && n.lastName.equals(lastName);
    }

    public int hashCode() {
        return 31*firstName.hashCode() + lastName.hashCode();
    }

    public String toString() {
	return firstName + " " + lastName;
    }

    public int compareTo(Name n) {
        int lastCmp = lastName.compareTo(n.lastName);
        return (lastCmp != 0 ? lastCmp : firstName.compareTo(n.firstName));
    }
}
```
Here's a program that builds a list of names and sorts them.
```java
public class NameSort {
    public static void main(String[] args) {
        Name nameArray[] = {
            new Name("John", "Smith"),
            new Name("Karl", "Ng"),
            new Name("Jeff", "Smith"),
            new Name("Tom", "Rich")
        };

        List<Name> names = Arrays.asList(nameArray);
        Collections.sort(names);
        System.out.println(names);
    }
}
```
If you run this program, here's what it prints.
```
[Karl Ng, Tom Rich, Jeff Smith, John Smith]
```