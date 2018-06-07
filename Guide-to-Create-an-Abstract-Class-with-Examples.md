This guide walks you through creating abstract classes with examples, gives idea and tips to create abstract classes in real projects.

## Basic of Abstract Class
### 1. Abstract Class
An abstract class is a class that is declared abstract—it may or may not include abstract methods.
Abstract classes cannot be instantiated, but they can be subclassed.

Example :
```java
public class AbstractClassCompleteExample {

	public static void main(String[] args) {
		Animals animals = new Cat();
		animals.sound();
		
		animals = new Dog();
		animals.sound();
	}
}

abstract class Animals{
	private String name;
	
	// All kind of animals eat food so make this common to all animals
	public void eat(){
		System.out.println(" Eating ..........");
	}
	
	// The make different sounds. They will provide their own implementation
	abstract void sound();
	
}

class Cat extends Animals{

	@Override
	void sound() {
		System.out.println("Meoww Meoww ........");
	}
}

class Dog extends Animals {

	@Override
	void sound() {
		System.out.println("Woof Woof ........");
	}
}
```

### 2. Abstract Method
An abstract method is a method that is declared without an implementation (without braces, and followed by a semicolon), like this:

Example :
```java
abstract class AbstractShape{
    abstract void draw();
    abstract void moveTo(double deltaX, double deltaY);
}
```
### 3. If a class includes abstract methods, then the class itself must be declared abstract
Example:
```java
public abstract class AbstractClassExample {
   // declare fields
   // declare nonabstract methods
   abstract void abstractMethod();
}
```
### 4. When an abstract class is subclassed
The subclass usually provides implementations for all of the abstract methods in its parent class. However, if it does not, then the subclass must also be declared abstract.
For example :
```java
abstract class AbstractShape{
    abstract void draw();
}

//The abstract method draw in type Shape can only be defined by an abstract class
abstract class Shape extends AbstractShape{

    @Override
    abstract void draw();
    
    /*@Override
    void draw() {
        // TODO Auto-generated method stub
        
    }*/
}
```
### 5. Abstract class complete example
class diagram of GraphicObject
```java
package com.ramesh.corejava.devguide.abstractclass;

public abstract class GraphicObject {
	int x, y;
	
	public GraphicObject(int x, int y) {
		super();
		this.x = x;
		this.y = y;
	}

	void moveTo(int newX, int newY) {
		System.out.println(" move GraphicObjects points :: " + newX + " " + newY);
    }
	
	abstract void draw();
    abstract void resize();
}

class Reactangle extends GraphicObject{

	public Reactangle(int x, int y) {
		super(x, y);
		// TODO Auto-generated constructor stub
	}

	@Override
	void draw() {
		// TODO Auto-generated method stub
		
	}

	@Override
	void resize() {
		// TODO Auto-generated method stub
		
	}
	
}


class Line extends GraphicObject{

	public Line(int x, int y) {
		super(x, y);
		// TODO Auto-generated constructor stub
	}

	@Override
	void draw() {
		// TODO Auto-generated method stub
		
	}

	@Override
	void resize() {
		// TODO Auto-generated method stub
		
	}
	
}

class Circle extends GraphicObject{

	public Circle(int x, int y) {
		super(x, y);
		// TODO Auto-generated constructor stub
	}

	@Override
	void draw() {
		// TODO Auto-generated method stub
		
	}

	@Override
	void resize() {
		// TODO Auto-generated method stub
		
	}
	
}
```
### 6. When an Abstract Class Implements an Interface
it was noted that a class that implements an interface must implement all of the interface's methods. It is possible, however, to define a class that does not implement all of the interface's methods, provided that the class is declared to be abstract. For example,
```java 
 interface A {
    void a();

    void b();

    void c();

    void d();
}

// The abstract class can also be used to provide some implementation of the interface. 
//In such case, the end user may not be forced to override all the methods of the interface.
abstract class B implements A {
    public void c() {
        System.out.println("I am c");
    }
}

class M extends B {
    public void a() {
        System.out.println("I am a");
    }

    public void b() {
        System.out.println("I am b");
    }

    public void d() {
        System.out.println("I am d");
    }
}

class Test5 {
    public static void main(String args[]) {
        final A a = new M();
        a.a();
        a.b();
        a.c();
        a.d();
    }
}
```
Let's see some examples of using Abstract classes in real projects.

## Abstract Class Real-world Examples
 
### Example 1: Employee, Contractor, and FullTimeEmployee Example
 In this example, we create abstract `Employee` class and which contains `abstractcalculateSalary ()` method. Let the subclasses extend `Employee` class and `implementcalculateSalary()` method.

Let's create `Contractor` and `FullTimeEmployee` classes as we know that the salary structure for contractor and full-time employees are different so let these classes to override and implement `calculateSalary` method.

Class Diagram


**Source code**
Step 1: Let's first create the superclass `Employee`. Note the usage of `abstract` keyword in class definition. This marks the class to be abstract, which means it can not be instantiated directly. We define a method called `calculateSalary()` as an abstract method. This way you leave the implementation of this method to the inheritors of the Employee class.
```java
public abstract class Employee {
 
 private String name;
 private int paymentPerHour;
 
 public Employee(String name, int paymentPerHour) {
  this.name = name;
  this.paymentPerHour = paymentPerHour;
 }
 
 public abstract int calculateSalary();
 public String getName() {
  return name;
 }
 public void setName(String name) {
  this.name = name;
 }
 public int getPaymentPerHour() {
  return paymentPerHour;
 }
 public void setPaymentPerHour(int paymentPerHour) {
  this.paymentPerHour = paymentPerHour;
 }
}
```
Step 2: The `Contractor` class inherits all properties from its parent Employee but have to provide its own implementation to `calculateSalary()` method. In this case, we multiply the value of payment per hour with given working hours.
```java
public class Contractor extends Employee {
 
 private int workingHours;
 public Contractor(String name, int paymentPerHour, int workingHours) {
  super(name, paymentPerHour);
  this.workingHours = workingHours;
 }
 @Override
 public int calculateSalary() {
  return getPaymentPerHour() * workingHours;
 }
}
```
Step 3: The `FullTimeEmployee` also has it’s own implementation ofcalculateSalary()method. In this case we just multiply by constant 8 hours.
```java
public class FullTimeEmployee extends Employee {
 public FullTimeEmployee(String name, int paymentPerHour) {
  super(name, paymentPerHour);
 }
 @Override
 public int calculateSalary() {
  return getPaymentPerHour() * 8;
 }
}
```
Step 4 : Let's create test class to test `Abstraction`.
```java
public class Abstraction {

 public static void main(String[] args) {

  Employee contractor = new Contractor("contractor", 10, 10);
  Employee fullTimeEmployee = new FullTimeEmployee("full time employee", 8);
  System.out.println(contractor.calculateSalary());
  System.out.println(fullTimeEmployee.calculateSalary());
 }
}
```
### Example 2: Shapes as Abstraction class
Consider the second example Shapes base type is “shape” and each shape has a color, size and so on. From this, specific types of shapes are derived(inherited)-circle, square, triangle and so on.
The area for these shapes are different so make the area() method abstract and let the subclasses to override and implement.
```java
abstract class Shape {
 String color;

 // these are abstract methods
 abstract double area();

 public abstract String toString();

 // abstract class can have constructor
 public Shape(String color) {
  System.out.println("Shape constructor called");
  this.color = color;
 }

 // this is a concrete method
 public String getColor() {
  return color;
 }
}

class Circle extends Shape {
 double radius;

 public Circle(String color, double radius) {

  // calling Shape constructor
  super(color);
  System.out.println("Circle constructor called");
  this.radius = radius;
 }

 @Override
 double area() {
  return Math.PI * Math.pow(radius, 2);
 }

 @Override
 public String toString() {
  return "Circle color is " + super.color + "and area is : " + area();
 }

}

class Rectangle extends Shape {

 double length;
 double width;

 public Rectangle(String color, double length, double width) {
  // calling Shape constructor
  super(color);
  System.out.println("Rectangle constructor called");
  this.length = length;
  this.width = width;
 }

 @Override
 double area() {
  return length * width;
 }

 @Override
 public String toString() {
  return "Rectangle color is " + super.color + "and area is : " + area();
 }

}

public class Example2 {
 public static void main(String[] args) {
  Shape s1 = new Circle("Red", 2.2);
  Shape s2 = new Rectangle("Yellow", 2, 4);

  System.out.println(s1.toString());
  System.out.println(s2.toString());
 }
}
```
## Summay
* An abstract class is a class that is declared with abstract keyword.
* An abstract method is a method that is declared without an implementation.
* An abstract class may or may not have all abstract methods. Some of them can be concrete methods
* A method defined abstract must always be redefined in the subclass, thus making overriding compulsory OR either make subclass itself abstract.
* Any class that contains one or more abstract methods must also be declared with abstract keyword.
* There can be no object of an abstract class. That is, an abstract class can not be directly instantiated with the new operator.
* An abstract class can have parameterized constructors and default constructor is always present in an abstract class.