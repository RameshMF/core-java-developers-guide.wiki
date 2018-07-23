# Guide to List Interface and it's LinkedList Implementation
In this guide, we see the Implementation of LinkedList class using examples.

## What will we learn?

1. Overview of LinkedList class
1. Add elements LinkedList API's with Examples
* add(String element)
* add(int index, String element)
* addFirst(String e)
* addLast(String e)
* addAll(Collection<? extends String> c)

3. Remove elements LinkedList API's with Examples
* removeFirst()
* removeLast()
* remove(Object o)
* removeIf(Predicate<? super String> filter)
* clear()
4. Retrieve elements LinkedList API's with Examples
* getFirst()
* getLast()
* get(int index)

5. Search elements LinkedList API's with Examples
* contains(Object o)
* indexOf(Object o)
* lastIndexOf(Object o)
6. Iterate LinkedList using Java 8 forEach() method
* forEach(Consumer<? super String> action)
* Iterator<String> java.util.AbstractSequentialList.iterator()
7. Difference between ArrayList and LinkedList

## 1. Overview of LinkedList class
Java LinkedList class uses doubly linked list to store the elements. It provides a linked-list data structure. It inherits the AbstractList class and implements List and Deque interfaces.

**The important points about Java LinkedList are:**

* Java LinkedList class can contain duplicate elements.
* Java LinkedList class maintains insertion order.
* In Java LinkedList class, manipulation is fast because no shifting needs to be occurred.
* The LinkedList class implements Queue and Deque interfaces. Therefore, It can also be used as a Queue, Deque or Stack.
* Java LinkedList is not thread-safe. You must explicitly synchronize concurrent modifications to the LinkedList in a multi-threaded environment.

## 2. Add elements LinkedList API's with Examples

Let's discuss adding elements to LinkedList using different methods.
```java
LinkedList<String> linkedList = new LinkedList<>();
```
### add(String element)
Adding new elements to the end of the LinkedList using _add()_ method.
```java
LinkedList<String> linkedList = new LinkedList<>();
linkedList.add("A");
linkedList.add("B");
linkedList.add("C");
```
### add(int index, String element)
Adding an element at the specified position in the LinkedList using index method - _add(index, element)_
```java
LinkedList<String> linkedList = new LinkedList<>();
linkedList.add("A");
linkedList.add("B");
linkedList.add("C");
linkedList.add(3, "L");
System.out.println("After add(3, \"D\") : " + linkedList);
```
### addFirst(String e)
Adding an element at the beginning of the LinkedList using _addFirst()_ method
```java
LinkedList<String> linkedList = new LinkedList<>();
linkedList.addFirst("R");
````
### addLast(String e)
Adding an element at the end of the LinkedList using _addLast()_ method
```java
LinkedList<String> linkedList = new LinkedList<>();
linkedList.add("A");
linkedList.add("B");
linkedList.add("C");
linkedList.add(3, "L");
linkedList.addLast("J");
System.out.println("After addLast(\"F\") : " + linkedList);
```
### addAll(Collection<? extends String> c)
Adding all the elements from an existing collection to the end of the LinkedList
```
List<String> secondList= new ArrayList<>();
secondList.add("Jesse");
secondList.add("Walt");
linkedList.addAll(secondList);
System.out.println("After addAll(secondList) : " + linkedList);
```
## 3. Remove elements LinkedList API's with Examples

Let's first create LinkedList with few fruits and then use remove methods to remove fruits from LinkedList.
```java
LinkedList<String> fruitList = new LinkedList<>();

fruitList.add("Apple");
fruitList.add("banana");
fruitList.add("mango");
fruitList.add("Pinaple");

System.out.println("Initial LinkedList = " + fruitList);
```
### removeFirst()
Remove the first element in the LinkedList. Throws NoSuchElementException if the LinkedList is empty.
```java
String element = fruitList.removeFirst();   
System.out.println("Removed the first element " + element + " => " + fruitList);
```
### removeLast()
Remove the last element in the LinkedList.Throws NoSuchElementException if the LinkedList is empty
```java
element = fruitList.removeLast();    
System.out.println("Removed the last element " + element + " => " + fruitList);
```
### remove(Object o)
Remove the first occurrence of the specified element from the LinkedList
boolean isRemoved = fruitList.remove("banana");
if(isRemoved) {
	System.out.println("Removed banana => " + fruitList);
}

### removeIf(Predicate<? super String> filter)
Removes all of the elements of this collection that satisfy the given predicate. Errors or runtime exceptions thrown during iteration or by the predicate are relayed to the caller.
```java
fruitList.removeIf(programmingLanguage -> programmingLanguage.startsWith("C"));
System.out.println("Removed elements starting with C => " + fruitList);
```
### clear()
Removes all of the elements from this list. The list will be empty after this call returns.
```java
fruitList.clear();
System.out.println("Cleared the LinkedList => " + fruitList);
```
## 4. Retrieve elements LinkedList API's with Examples

A LinkedList containing Stock Prices of a company for the last 6 days
```java
        LinkedList<Double> stockPrices = new LinkedList<>();

        stockPrices.add(45.00);
        stockPrices.add(51.00);
        stockPrices.add(62.50);
        stockPrices.add(42.75);
        stockPrices.add(36.80);
        stockPrices.add(68.40);
```
### getFirst()
Returns the first element in this list.
```java
  Double firstElement = stockPrices.getFirst();
  System.out.println("Initial Stock Price : " + firstElement);
```
### getLast()
Returns the last element in this list.
```java
 Double lastElement = stockPrices.getLast();
 System.out.println("Current Stock Price : " + lastElement);
```
### get(int index)
Getting the element at a given position in the LinkedList
```java
 Double stockPriceOn3rdDay = stockPrices.get(2);
 System.out.println("Stock Price on 3rd Day : " + stockPriceOn3rdDay);
```
## 5. Search elements LinkedList API's with Examples

Let's create list of employees and apply LinkedList search methods.
```java
LinkedList<String> employees = new LinkedList<>();

employees.add("John");
employees.add("David");
employees.add("Lara");
employees.add("Chris");
employees.add("Steve");
employees.add("David");
````
### contains(Object o)

Check if the LinkedList contains an element
```java
System.out.println("Does Employees LinkedList contain \"Lara\"? : " + employees.contains("Lara"));
```
### indexOf(Object o)
Find the index of the first occurrence of an element in the LinkedList
```java
System.out.println("indexOf \"Steve\" : " + employees.indexOf("Steve"));
System.out.println("indexOf \"Mark\" : " + employees.indexOf("Mark"));
```
### lastIndexOf(Object o)
Find the index of the last occurrence of an element in the LinkedList
```java
System.out.println("lastIndexOf \"David\" : " + employees.lastIndexOf("David"));
System.out.println("lastIndexOf \"Bob\" : " + employees.lastIndexOf("Bob"));
```

## 6. Iterate LinkedList using Java 8 forEach() method
Let's create an example to list number of customers and maintain the insertion order.
### forEach(Consumer<? super String> action)
Performs the given action for each element of the Iterable until all elements have been processed or the action throws an exception. Unless otherwise specified by the implementing class, actions are performed in the order of iteration (if an iteration order is specified). Exceptions thrown by the action are relayed to the caller.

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
### Iterator<String> java.util.AbstractSequentialList.iterator()
Returns an iterator over the elements in this list (in proper sequence).

This implementation merely returns a list iterator over the list.

```java
Iterator<Customer> customerIterator= listOfCustomer .iterator();
while (customerIterator.hasNext()) {
	Customer customer= customerIterator.next();
	System.out.println(customer.getName);
}
```
## 7. Difference Between ArrayList and LinkedList

<table>
<tbody><tr><td>
<div id="bottomnextup">

<a class="next" href="ListIterator-interface-in-collection-framework">next →</a>
<a class="next" href="LinkedList-in-collection-framework">← prev</a>

</div>
<h1 class="h1">Difference between ArrayList and LinkedList</h1>
<p>ArrayList and LinkedList both implements List interface and maintains insertion order. Both are non synchronized classes.</p>
<p>But there are many differences between ArrayList and LinkedList classes that are given below.</p>

<table class="alt">
<tbody><tr><th>ArrayList</th><th>LinkedList</th></tr>
<tr><td>1) ArrayList internally uses <strong>dynamic array</strong> to store the elements.</td><td>LinkedList internally uses <strong>doubly linked list</strong> to store the elements.</td></tr>
<tr><td>2) Manipulation with ArrayList is <strong>slow</strong> because it internally uses array. If any element is removed from the array, all the bits are shifted in memory.</td><td>Manipulation with LinkedList is <strong>faster</strong> than ArrayList because it uses doubly linked list so no bit shifting is required in memory.</td></tr>
<tr><td>3) ArrayList class can <strong>act as a list</strong> only because it implements List only.</td><td>LinkedList class can <strong>act as a list and queue</strong> both because it implements List and Deque interfaces.</td></tr>
<tr><td>4) ArrayList is <strong>better for storing and accessing</strong> data.</td><td>LinkedList is <strong>better for manipulating</strong> data.</td></tr>
</tbody></table>

<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- CM_JTP_WTC_Responsive -->
<ins class="adsbygoogle cm_jtp_wtc_responsive" style="display: inline-block; width: 336px; height: 280px;" data-ad-client="ca-pub-4699858549023382" data-ad-slot="6746133113" data-adsbygoogle-status="done"><ins id="aswift_2_expand" style="display:inline-table;border:none;height:280px;margin:0;padding:0;position:relative;visibility:visible;width:336px;background-color:transparent;"><ins id="aswift_2_anchor" style="display:block;border:none;height:280px;margin:0;padding:0;position:relative;visibility:visible;width:336px;background-color:transparent;"><iframe width="336" height="280" frameborder="0" marginwidth="0" marginheight="0" vspace="0" hspace="0" allowtransparency="true" scrolling="no" allowfullscreen="true" onload="var i=this.id,s=window.google_iframe_oncopy,H=s&amp;&amp;s.handlers,h=H&amp;&amp;H[i],w=this.contentWindow,d;try{d=w.document}catch(e){}if(h&amp;&amp;d&amp;&amp;(!d.body||!d.body.firstChild)){if(h.call){setTimeout(h,0)}else if(h.match){try{h=s.upd(h,i)}catch(e){}w.location.replace(h)}}" id="aswift_2" name="aswift_2" style="left:0;position:absolute;top:0;width:336px;height:280px;"></iframe></ins></ins></ins>
<script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

<h3 class="h2">Example of ArrayList and LinkedList in Java</h3>
<p>Let's see a simple example where we are using ArrayList and LinkedList both.</p>
<div class="codeblock"><div class="dp-highlighter"><div class="bar"><div class="tools"><a href="#" onclick="dp.sh.Toolbar.Command('ViewSource',this);return false;"></a><a href="#" onclick="dp.sh.Toolbar.Command('PrintSource',this);return false;"></a><a href="#" onclick="dp.sh.Toolbar.Command('About',this);return false;"></a></div></div><ol start="1" class="dp-j"><li class="alt"><span><span class="keyword">import</span><span>&nbsp;java.util.*;&nbsp;&nbsp;&nbsp;&nbsp;</span></span></li><li class=""><span><span class="keyword">class</span><span>&nbsp;TestArrayLinked{&nbsp;&nbsp;&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;<span class="keyword">public</span><span>&nbsp;</span><span class="keyword">static</span><span>&nbsp;</span><span class="keyword">void</span><span>&nbsp;main(String&nbsp;args[]){&nbsp;&nbsp;&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></li><li class="alt"><span>&nbsp;&nbsp;List&lt;String&gt;&nbsp;al=<span class="keyword">new</span><span>&nbsp;ArrayList&lt;String&gt;();</span><span class="comment">//creating&nbsp;arraylist&nbsp;&nbsp;</span><span>&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;al.add(<span class="string">"Ravi"</span><span>);</span><span class="comment">//adding&nbsp;object&nbsp;in&nbsp;arraylist&nbsp;&nbsp;</span><span>&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;al.add(<span class="string">"Vijay"</span><span>);&nbsp;&nbsp;&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;al.add(<span class="string">"Ravi"</span><span>);&nbsp;&nbsp;&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;al.add(<span class="string">"Ajay"</span><span>);&nbsp;&nbsp;&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;</span></li><li class="alt"><span>&nbsp;&nbsp;List&lt;String&gt;&nbsp;al2=<span class="keyword">new</span><span>&nbsp;LinkedList&lt;String&gt;();</span><span class="comment">//creating&nbsp;linkedlist&nbsp;&nbsp;</span><span>&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;al2.add(<span class="string">"James"</span><span>);</span><span class="comment">//adding&nbsp;object&nbsp;in&nbsp;linkedlist&nbsp;&nbsp;</span><span>&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;al2.add(<span class="string">"Serena"</span><span>);&nbsp;&nbsp;&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;al2.add(<span class="string">"Swati"</span><span>);&nbsp;&nbsp;&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;al2.add(<span class="string">"Junaid"</span><span>);&nbsp;&nbsp;&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;</span></li><li class="alt"><span>&nbsp;&nbsp;System.out.println(<span class="string">"arraylist:&nbsp;"</span><span>+al);&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;System.out.println(<span class="string">"linkedlist:&nbsp;"</span><span>+al2);&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;}&nbsp;&nbsp;&nbsp;&nbsp;</span></li><li class=""><span>}&nbsp;&nbsp;&nbsp;&nbsp;</span></li></ol></div><textarea name="code" class="java" style="display: none;">import java.util.*;  
class TestArrayLinked{  
 public static void main(String args[]){  
   
  List&lt;String&gt; al=new ArrayList&lt;String&gt;();//creating arraylist  
  al.add("Ravi");//adding object in arraylist  
  al.add("Vijay");  
  al.add("Ravi");  
  al.add("Ajay");  
  
  List&lt;String&gt; al2=new LinkedList&lt;String&gt;();//creating linkedlist  
  al2.add("James");//adding object in linkedlist  
  al2.add("Serena");  
  al2.add("Swati");  
  al2.add("Junaid");  
  
  System.out.println("arraylist: "+al);
  System.out.println("linkedlist: "+al2);
 }  
}  
</textarea></div>
<span class="testit"><a href="http://www.javatpoint.com/opr/test.jsp?filename=TestArrayLinked" target="_blank">Test it Now</a></span>

<p>Output:</p>
<div class="codeblock3"><pre>arraylist: [Ravi,Vijay,Ravi,Ajay]
linkedlist: [James,Serena,Swati,Junaid]
</pre></div>


<div class="nexttopicdiv">
<span class="nexttopictext">Next Topic</span><span class="nexttopiclink"><a href="ListIterator-interface-in-collection-framework">ListIterator in Java Collection</a></span>
</div>


<br><br>
<div id="bottomnext">
<a style="float:left" class="next" href="LinkedList-in-collection-framework">← prev</a>
<a style="float:right" class="next" href="ListIterator-interface-in-collection-framework">next →</a>
</div>
<br><br>
</td></tr>
</tbody></table>