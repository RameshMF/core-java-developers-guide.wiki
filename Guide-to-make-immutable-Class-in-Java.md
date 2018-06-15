What will you learn?
* Definition of Immutable class.
* Explanation of Immutable class.
* Rules to make a class immutable.
* Real World examples
* What are the advantages of immutability?
* Example how to make class Immutable ?
* Immutable class with the mutable field in it.
* Immutable class with collections as a field in it.
### Definition
An immutable class is simply a class whose instances cannot be modified. All of the information contained in each instance is provided when it is created and is fixed for the lifetime of the object.

### Explanation
When designing a new class, we need to consider whether it should be mutable (changeable) or immutable (not changeable), or maybe a little bit of both. Basically, an object is immutable if its state doesn’t change once the object has been created. Consequently, a class is immutable if its instances are immutable.
The Immutable pattern increases the robustness of object that share references to the same object & reduce the overhead of concurrent access to an object.

The Java platform libraries contain many immutable classes, including `String`, the boxed primitive classes, and `BigInteger` and `BigDecimal`. There are many good reasons for this: Immutable classes are easier to design, implement, and use than mutable classes. They are less prone to error and are more secure.

### Rules to make a class immutable
To make a class immutable, we need to follow these rules:

* Declare the class as final so it can’t be extended.
* Make all fields private so that direct access is not allowed.
* Don’t provide setter methods for variables
* Make all mutable fields final so that it’s value can be assigned only once.
* Initialize all the fields via a constructor performing a deep copy.
* Perform cloning of objects in the getter methods to return a copy rather than returning the actual object reference.

Real World examples
Some famous immutable classes in the Standard API:

* `java.lang.String` 
* The wrapper classes for the primitive types: `java.lang.Integer`, `java.lang.Byte`, `java.lang.Character`, `java.lang.Short`, `java.lang.Boolean`, `java.lang.Long`, `java.lang.Double`, `java.lang.Float`
* `java.lang.StackTraceElement` (used in building exception stacktraces).

* Most enum classes are immutable, but this in fact depends on the concrete case. (Don't implement mutable enums, this will screw you up somewhen.) I think that at least all enum classes in the standard API are in fact immutable.

* `java.math.BigInteger` and `java.math.BigDecimal` (at least objects of those classes themselves, subclasses could introduce mutability, though this is not a good idea)

* `java.io.File`. Note that this represents an object external to the VM (a file on the local system), which may or may not exist, and has some methods modifying and querying the state of this external object. But the File object itself stays immutable. (All other classes in java.io are mutable.)

* `java.awt.Font` - representing a font for drawing text on the screen (there may be some mutable subclasses, but this would certainly not be useful)

* `java.awt.BasicStroke` - a helper object for drawing lines on graphic contexts
* `java.awt.Color` - (at least objects of this class, some subclasses may be mutable or depending on some external factors (like system colors)), and most other implementations of java.awt.Paint like
* `java.awt.GradientPaint`, `java.awt.LinearGradientPaint` `java.awt.RadialGradientPaint`,
* `java.awt.Cursor` - representing the bitmap for the mouse cursor (here too, some subclasses may be mutable or depending on outer factors)

* `java.util.Locale` - representing a specific geographical, political, or cultural region.

* `java.util.UUID` - a as much as possible globally unique identifier

### What are the advantages of immutability?

* Immutable objects are automatically thread-safe, the overhead caused due to use of synchronization is avoided.
* Once created the state of the immutable object can not be changed so there is no possibility of them getting into an inconsistent state.
* The references to the immutable objects can be easily shared or cached without having to copy or clone them as there state can not be changed ever after construction.
* The best use of the immutable objects is as the keys of a map.

### Example how to make class Immutable
Let's apply above rules and make the **Complex** class as Immutable class.
```java
public final class Complex {
	private final double re;
	private final double im;
	public Complex(double re, double im) {
		this.re = re;
		this.im = im;
	}
	// Accessors with no corresponding mutators
	public double realPart() { return re; }
	public double imaginaryPart() { return im; }
	public Complex add(Complex c) {
		return new Complex(re + c.re, im + c.im);
	}
	public Complex subtract(Complex c) {
		return new Complex(re - c.re, im - c.im);
	}
	public Complex multiply(Complex c) {
		return new Complex(re * c.re - im * c.im,
		re * c.im + im * c.re);
	}
	public Complex divide(Complex c) {
		double tmp = c.re * c.re + c.im * c.im;
		return new Complex((re * c.re + im * c.im) / tmp,
		(im * c.re - re * c.im) / tmp);
	}
	@Override 
	public boolean equals(Object o) {
		if (o == this)
		return true;
		if (!(o instanceof Complex))
		return false;
		Complex c = (Complex) o;
		// See page 43 to find out why we use compare instead of ==
		return Double.compare(re, c.re) == 0 &&
		Double.compare(im, c.im) == 0;
	}
	
	@Override 
	public int hashCode() {
		int result = 17 + hashDouble(re);
		result = 31 * result + hashDouble(im);
		return result;
	}
	
	private int hashDouble(double val) {
		long longBits = Double.doubleToLongBits(re);
		return (int) (longBits ^ (longBits >>> 32));
	}
	
	@Override public String toString() {
		return "(" + re + " + " + im + "i)";
	}
}
 ```

### Immutable class with the mutable field in it.
**Employee** contains **address** reference variable.

```java
public class EmployeeImutableObjectExample {
	private final String name;
	private final int id;
	private final Address address;
	
	public EmployeeImutableObjectExample(String name, int id, Address address) throws CloneNotSupportedException {
		super();
		this.name = name;
		this.id = id;
		this.address = (Address) address.clone();
	}
	public String getName() {
		return name;
	}
	public int getId() {
		return id;
	}
	public Address getAddress() {
		return address;
	}
	
	
	@Override
	public String toString() {
		return "EmployeeImutableObjectExample [name=" + name + ", id=" + id + ", address="
				+ address + "]";
	}
	public static void main(String[] args) throws CloneNotSupportedException {
		final Address address = new Address(100, "pune");
		final EmployeeImutableObjectExample employee = new EmployeeImutableObjectExample("ramesh", 200, address);
		
		// Before changes to object
		System.out.println(" Before changes to object :: " + employee.toString());
		
		// Change the address object
		address.setAddress("mumbai");
		
		System.out.println(" After changes to object :: " + employee.toString());
	}
}


class Address implements Cloneable{
	private int id;
	private String address;
	
	
	public Address(int id, String address) {
		super();
		this.id = id;
		this.address = address;
	}
	public int getId() {
		return id;
	}
	public void setId(int id) {
		this.id = id;
	}
	public String getAddress() {
		return address;
	}
	public void setAddress(String address) {
		this.address = address;
	}
	
	@Override
	public String toString() {
		return "Address [id=" + id + ", address=" + address + "]";
	}
	@Override
	protected Object clone() throws CloneNotSupportedException {
		return super.clone();
	}
	
}
```
### Immutable class with collections as a field in it
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.Iterator;
import java.util.List;

public final class ComapnyMutableObjectExample {
	private final String name;
	private final int id;
	private final List<Employee> employees;
	
	public ComapnyMutableObjectExample(String name, int id, List<Employee> employees) throws CloneNotSupportedException {
		super();
		this.name = name;
		this.id = id;
		this.employees =  employees;
	}

	public String getName() {
		return name;
	}

	public int getId() {
		return id;
	}

	public List<Employee> getEmployees() {
		
		// Immutable
		return Collections.unmodifiableList(new ArrayList<>(employees));
		
		// Mutable
		//return employees;
	}
	
	public static void main(String[] args) throws CloneNotSupportedException {
		final List<Employee> employees = Arrays.asList(new Employee("ramesh", 100, "pune"),new Employee("ramesh", 100, "bengalore"));
		final ComapnyMutableObjectExample example = new ComapnyMutableObjectExample("Saama", 12, employees);
		
		System.out.println(example.toString());
		for (final Iterator iterator = employees.iterator(); iterator.hasNext();) {
			final Employee employee = (Employee) iterator.next();
			employee.setAddress("miraj");
		}
		System.out.println(example.toString());
		//System.out.println(example.clone());
	}

	@Override
	public String toString() {
		return "ComapnyMutableObjectExample [name=" + name + ", id=" + id + ", employees="
				+ employees + "]";
	}

} 


class Employee {
	private String name;
	private int id;
	private String address;
	
	
	public Employee(String name, int id, String address) {
		super();
		this.name = name;
		this.id = id;
		this.address = address;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public int getId() {
		return id;
	}
	public void setId(int id) {
		this.id = id;
	}
	public String getAddress() {
		return address;
	}
	public void setAddress(String address) {
		this.address = address;
	}
	@Override
	public String toString() {
		return "Employee [name=" + name + ", id=" + id + ", address=" + address + "]";
	}
}
```