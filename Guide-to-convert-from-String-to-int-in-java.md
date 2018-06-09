We can convert String to int in java using **Integer.parseInt()** method. To convert String into Integer, we can use **Integer.valueOf()** method which returns instance of Integer class.

### Scenario
It is generally used if we have to perform mathematical operations on the string that contains number. Whenever we get data from textfield or textarea, entered data is received as a string. If entered data is integer, we need to convert string to int. To do so, we use Integer.parseInt() method.

### Signature
The **parseInt()** is the static method of Integer class. The signature of **parseInt()** method is given below:
```java
public static int parseInt(String s)  
```
### Java String to int Example: Integer.parseInt()
Let's see the simple code to convert string to int in java.
```java
int i=Integer.parseInt("200");  
```
Let's see the simple example of converting String to int in java.
```java
public class StringToIntExample{  
		public static void main(String args[]){  
		String s="200";  
		int i=Integer.parseInt(s);  
		System.out.println(s+100);//200100 because + is string concatenation operator  
		System.out.println(i+100);//300 because + is binary plus operator  
	}
}  
```
