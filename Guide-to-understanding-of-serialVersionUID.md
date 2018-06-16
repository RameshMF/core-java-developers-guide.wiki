```
Important: The serialVersionUID have to match during the serialization 
           and deserialization process.
```
The `serialVersionUID` is used as a **version control** in a `Serializable` class. If you do not explicitly declare a `serialVersionUID`, JVM will do it for you automatically, based on various aspects of your Serializable class, as described in the [Java(TM) Object Serialization Specification](https://docs.oracle.com/javase/1.5.0/docs/api/java/io/Serializable.html).

### Serialization with serialVersionUID Example
let start an example to understand how Serializable class use SerialVersionUID to implement version control.

Create a Employee class with a serialVersionUID of 2L.
Example:
```java
class Employee implements Serializable {
	private static final long serialVersionUID = 2L;
	private int id;
	private String name;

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
Now write the code to serialize the employee object.
In the example, **serilizeProcessing()** private methods perform serialization and write the employee object to **employee.txt** file.
```java
public class SerializationWithSerialVersionUID {

	public static void main(String[] args) throws IOException, ClassNotFoundException {
		final Employee employee = new Employee();
		employee.setId(100);
		employee.setName("ramesh");
		serilizeProcessing(employee);
	}

	private static void serilizeProcessing(Employee employee)
			throws IOException {
		final FileOutputStream fout = new FileOutputStream("employee.txt");
		final ObjectOutputStream out = new ObjectOutputStream(fout);
		out.writeObject(employee);
		out.flush();
		System.out.println("success");
	}
}
```
### Deserialization Example
A simple class to deserialize the Employee object from file – “c:\\employees.txt” file.
In the example, **deSerilizeProcessing()** private methods perform deserialization.
```java

public class DeserializationWithSerialVersionUID {

	public static void main(String[] args) throws IOException, ClassNotFoundException {
		final Employee employee = new Employee();
		employee.setId(100);
		employee.setName("ramesh");
		deSerilizeProcessing();
	}

	
	private static void deSerilizeProcessing() throws IOException, ClassNotFoundException {
		final ObjectInputStream in = new ObjectInputStream(new FileInputStream(
				"employees.txt"));
		final Employee employee = (Employee) in.readObject();
		System.out.println(" printing employee object details");
		System.out.println(employee.getId() + " " + employee.getName());
		in.close();
	}

}
```
### Demonstrating the use of serialVersionUID
Let do some testing to demonstrate the use of serialVersionUID.
**Same serialVersionUID**

Same serialVersionUID , there is no problem during the deserialization process.
Output: 
```
100 ramesh
```
**Different serialVersionUID**

In Employee.java, change the serialVersionUID to 3L (it was 2L), and compile it again.
```
java.io.InvalidClassException: Employee; local class incompatible: 
stream classdesc serialVersionUID = 2, local class serialVersionUID = 3
```
The “InvalidClassException” will raise, because you write a serialization class with serialVersionUID “2L” but try to retrieve it back with updated serialization class, serialVersionUID “3L”.
```
Important: The serialVersionUID have to match during the serialization and deserialization process.
```

### What’s wrong with the default serialVersionUID?
If no serialVersionUID is declared, JVM will use its own algorithm to generate a default SerialVersionUID, you can check the algorithm here.

The default serialVersionUID computation is highly sensitive to class details and may vary from different JVM implementation, and result in an unexpected InvalidClassExceptions during the deserialization process.

### Client / Server environment
– Client is using SUN’s JVM in Windows.
– Server is using JRockit in Linux.

The client sends a serializable class with default generated serialVersionUID (e.g 123L) to the server over socket, the server may generate a different serialVersionUID (e.g 124L) during deserialization process, and raises an unexpected InvalidClassExceptions.

### File / Database environment
– App #1 is using SUN’s JVM in Windows.
– App #2 is using JRockit in Linux.

Serialization has allowed to save into a file or database. App #1 stores a serializable class into database by default generated serialVersionUID (e.g 123L), while App #2 may generate a different serialVersionUID (e.g 124L) during deserialization process, and raise an unexpected InvalidClassExceptions.

You can check here for the List of the JVM implementation.

### How to generate serialVersionUID
You can use JDK “serialver” or Eclipse IDE to generate serialVersionUID automatically, see detail.

### Conclusion
SUN is highly recommended developers to declare the serialVersionUID in order to avoid the different JVM issue listed above, however I rather recommend you should understand what is serialization, how serialVersionUID implement version control and why your class need to use serialization. Understand the serialVersionUID concept is better than blindfold to any recommendation.

### Reference
https://www.mkyong.com/java-best-practices/understand-the-serialversionuid/
