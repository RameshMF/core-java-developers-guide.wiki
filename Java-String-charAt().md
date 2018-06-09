The java string charAt() method returns a char value at the given index number. The index number starts from 0. It returns StringIndexOutOfBoundsException if given index number is greater than this string or negative index number.

### Signature
The signature of string charAt() method is given below:
```java
public char charAt(int index)
```
### Parameter
index : index number, starts with 0
### Returns
char value
### Specified by
CharSequence interface
### Throws
StringIndexOutOfBoundsException : if index is negative value or greater than this string length.

### Java String charAt() method example
```java
public class CharAtExample{  
	public static void main(String args[]){  
		String name="javatpoint";  
		char ch=name.charAt(4);//returns the char value at the 4th index  
		System.out.println(ch);  
	}
}  
```
### StringIndexOutOfBoundsException with charAt()
Let's see the example of charAt() method where we are passing greater index value. In such case, it throws StringIndexOutOfBoundsException at run time.
```java
public class CharAtExample{  
	public static void main(String args[]){  
		String name="javatpoint";  
		char ch=name.charAt(10);//returns the char value at the 10th index  
		System.out.println(ch);  
	}
}  
```
Output:
```
Exception in thread "main" java.lang.StringIndexOutOfBoundsException: 
String index out of range: 10
at java.lang.String.charAt(String.java:658)
at CharAtExample.main(CharAtExample.java:4)
```

