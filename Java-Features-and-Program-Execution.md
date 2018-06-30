<article class="markdown-body entry-content" itemprop="text"><h1><a id="user-content-java-features-and-program-execution" class="anchor" aria-hidden="true" href="#java-features-and-program-execution"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Java Features and Program Execution</h1>
<p>Java is a <strong>programming language</strong> and a <strong>platform</strong>.</p>
<p><strong>Platform:</strong> Any hardware or software environment in which a program runs, is known as a platform. Since Java has its own runtime environment (JRE) and Application Programming Interface (API), it is called platform.</p>
<h2><a id="user-content-features-of-java-" class="anchor" aria-hidden="true" href="#features-of-java-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Features of Java :</h2>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/34343690-2fd47db0-e9ff-11e7-9630-75423dda7eaa.png"><img src="https://user-images.githubusercontent.com/2780145/34343690-2fd47db0-e9ff-11e7-9630-75423dda7eaa.png" alt="java-features" style="max-width:100%;"></a></p>
<ul>
<li>
<p><strong>Simple:</strong></p>
<ul>
<li>User friendly syntax based on C++</li>
<li>It has Automatic Garbage Collection</li>
<li>It has Rich set of APIs</li>
<li>Removed confusing features - explicit pointers, operator overloading, multiple inheritance, etc</li>
</ul>
</li>
<li>
<p><strong>Object-oriented:</strong></p>
<ul>
<li>In Java, we organize the software as a combination of different types of objects that incorporates both data and behaviour.</li>
<li>Based on the concept of Objects, Class, Inheritance, Polymorphism, Abstraction, Encapsulation</li>
</ul>
</li>
<li>
<p><strong>Platform Independent:</strong></p>
<ul>
<li>Java provides software-based platform. It has two components:
<ul>
<li>JRE (Runtime Environment)</li>
<li>API (Application Programming Interface)</li>
</ul>
</li>
<li>Java code is compiled by the compiler and converted into bytecode. This bytecode is a platform-independent. Can run on many platforms - Windows, Linux, Mac, etc.</li>
</ul>
</li>
<li>
<p><strong>Secured:</strong></p>
<ul>
<li><strong>No explicit pointer</strong></li>
<li><strong>JVM -</strong> java Programs run inside virtual machine sandbox</li>
<li><strong>Classloader -</strong> adds security by separating the package for the classes of the local file system from those that are imported from network sources.</li>
<li><strong>Bytecode Verifier -</strong> checks the code fragments for illegal code that can violate access right to objects.</li>
<li><strong>Security Manager -</strong> determines what resources a class can access such as reading and writing to the local disk.</li>
<li><strong>More -</strong> developers can add extra security through SSL, JAAS, Cryptography etc.</li>
</ul>
</li>
<li>
<p><strong>Robust:</strong></p>
<ul>
<li><strong>Good memory management -</strong> automatic garbage collection.</li>
<li><strong>No pointers -</strong> increses security.</li>
<li><strong>Exception handling -</strong> increses robustness against errors.</li>
<li><strong>Strongly typed -</strong> every variable must be declared with a data type.</li>
<li><strong>Statically typed -</strong> type checking of variables is performed at compile time.</li>
</ul>
</li>
<li>
<p><strong>Architecture-Neutral:</strong></p>
<ul>
<li>There is no implementation dependent features. e.g. size of primitive types is fixed.</li>
</ul>
</li>
<li>
<p><strong>Portable:</strong></p>
<ul>
<li>Write Once and Run Anywhere.</li>
</ul>
</li>
<li>
<p><strong>interpreted:</strong></p>
<ul>
<li>Java is compiled to bytecodes, which are interpreted by a Java run-time environment.</li>
<li>The interpreter reads bytecode stream then execute the instructions.</li>
</ul>
</li>
<li>
<p><strong>High-Performance:</strong></p>
<ul>
<li><strong>Uses ByteCode -</strong> Java is faster than traditional interpreted languages since byte code is "close" to native code.</li>
<li><strong>Just-In-Time (JIT) -</strong> it is designed to support JIT compilers, which dynamically compile bytecodes to machine code.</li>
<li><strong>Garbage collector -</strong> collect the unused memory space and improve the performance of the application.</li>
<li>NOTE: Java is still slower than a compiled language like C/C++.</li>
</ul>
</li>
<li>
<p><strong>Distributed:</strong></p>
<ul>
<li>We can create distributed applications in java. RMI and EJB are used for creating distributed applications.</li>
<li>We may access files by calling the methods from any machine on the internet.</li>
</ul>
</li>
<li>
<p><strong>Multi-threaded:</strong></p>
<ul>
<li>A thread is like a separate program, executing concurrently. We can write Java programs that deal with many tasks at once by defining multiple threads.</li>
<li>The main advantage of multi-threading is that it doesn't occupy memory for each thread. It shares a common memory area.</li>
<li>Threads are important for multi-media, Web applications etc.</li>
</ul>
</li>
<li>
<p><strong>Dynamic:</strong></p>
<ul>
<li><strong>Dynamic Compilation (JIT) -</strong> Implementations to gain performance during program execution. The machine code emitted by a dynamic compiler is constructed and optimized at program runtime, the use of dynamic compilation enables optimizations for efficiency.</li>
<li><strong>Load on Demand -</strong> Loads in classes as they are needed, even from across the network.</li>
<li><strong>Dynamic memory allocation -</strong> All Java objects are dynamically allocated.</li>
<li><strong>Dynamic Polymorphism -</strong> Compiler doesn’t know which method to be called in advance. JVM decides which method to called at run time.</li>
</ul>
</li>
</ul>
<h2><a id="user-content-java-program-execution-process-" class="anchor" aria-hidden="true" href="#java-program-execution-process-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Java Program Execution Process :</h2>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/34343683-d3aea7e0-e9fe-11e7-866d-26a8857e04c9.png"><img src="https://user-images.githubusercontent.com/2780145/34343683-d3aea7e0-e9fe-11e7-866d-26a8857e04c9.png" alt="java-execution-process" style="max-width:100%;"></a></p>
<h2><a id="user-content-jdk---jre---jvm---jit-" class="anchor" aria-hidden="true" href="#jdk---jre---jvm---jit-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>JDK - JRE - JVM - JIT :</h2>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/34342877-771d2796-e9e4-11e7-9d18-98ed672a4b53.png"><img src="https://user-images.githubusercontent.com/2780145/34342877-771d2796-e9e4-11e7-9d18-98ed672a4b53.png" alt="jdk-jre-jvm-jit" style="max-width:100%;"></a></p>
<p><strong>Java Development Kit (JDK):</strong> It is a collection of development tools including JRE.</p>
<p><strong>Java Runtime Environment (JRE):</strong> It contains set of libraries and the JVM.</p>
<p><strong>Java Virtual Machine (JVM):</strong> It is an abstract machine. It is a specification that provides runtime environment in which java bytecode can be executed. The JVM performs following main tasks: Loads code, Verifies code, Executes code and Provides runtime environment.</p>
<p><strong>NOTE -</strong> JVMs are available for many hardware and software platforms. JVM, JRE and JDK are platform dependent because configuration of each OS differs. But, Java is platform independent.</p>
<h2><a id="user-content-internal-architecture-of-jvm-" class="anchor" aria-hidden="true" href="#internal-architecture-of-jvm-"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Internal Architecture of JVM :</h2>
<p><a target="_blank" href="https://user-images.githubusercontent.com/2780145/34343635-f405f2f2-e9fc-11e7-9628-28992defdd0b.png"><img src="https://user-images.githubusercontent.com/2780145/34343635-f405f2f2-e9fc-11e7-9628-28992defdd0b.png" alt="jvm-architecture" style="max-width:100%;"></a></p>
<p>JVM (Java Virtual Machine) has various sub components internally. You can see the most important ones in the above diagram.</p>
<ul>
<li>
<p><strong>Class loader sub system:</strong> JVM's class loader sub system performs 3 tasks</p>
<ul>
<li>It loads .class file into memory.</li>
<li>It verifies byte code instructions.</li>
<li>It allots memory required for the program.</li>
</ul>
</li>
<li>
<p><strong>Run time data area:</strong> This is the memory resource used by JVM and it is divided into 5 parts</p>
<ul>
<li><strong>Class (Method) area:</strong> Stores constant pool, field and method data, the code for methods.</li>
<li><strong>Heap:</strong> Objects are allocated on the heap.</li>
<li><strong>Java stacks:</strong> Java stacks are the places where the Java methods are executed. A Java stack contains frames. It holds local variables and partial results, and plays a part in method invocation and return. On each frame, a separate method is executed. Each thread has a private JVM stack, created at the same time as thread. A new frame is created each time a method is invoked. A frame is destroyed when its method invocation completes.</li>
<li><strong>Program counter registers:</strong> PC (program counter) register. It contains the address of the JVM instruction currently being executed.</li>
<li><strong>Native method stacks:</strong> Are places where native methods (eg. C language programs, etc) are executed.</li>
</ul>
</li>
<li>
<p><strong>Native method interface:</strong> Native method interface is a program that connects native methods libraries (C header files) with JVM for executing native methods.</p>
</li>
<li>
<p><strong>Native method library:</strong> Holds the native libraries information.</p>
</li>
<li>
<p><strong>Execution engine:</strong></p>
<ul>
<li><strong>Just-In-Time(JIT) compiler:</strong> It is used to improve the performance. It coverts byte code into machine code. JIT compiles parts of the byte code that have similar functionality at the same time, and hence reduces the amount of time needed for compilation.Here the term ?compiler? refers to a translator from the instruction set of a Java virtual machine (JVM) to the instruction set of a specific CPU.</li>
<li><strong>Interpreter:</strong> Read bytecode stream then execute the instructions.</li>
<li><strong>Virtual processor</strong></li>
<li><strong>NOTE -</strong> JVM uses optimization technique to decide which part to be interpreted and which part to be used with JIT compiler.</li>
</ul>
</li>
</ul>
</article>