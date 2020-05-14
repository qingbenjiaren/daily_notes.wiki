# Javaassit
Javassist 是一个开源的分析、编辑和创建 Java 字节码的类库。**一般情况下，对字节码文件进行修改是需要使用虚拟机指令的。而使用 Javassist，可以直接使用 java 编码的形式，而不需要了解虚拟机指令，就能动态改变类的结构，或者动态生成类。**
  
有个老几看着javassist，java妹妹几个字脱口而出，哈哈。不过这是题外话，下面先去浏览一下javassist的官网。
  
## 官网的简介
 Javassist（Java编程助手）使Java字节码操作变得简单。它是一个用Java编辑字节码的**类库**。它使Java程序可以在运行时定义新类，并在JVM加载它时修改类文件。与其他类似的字节码编辑器不同，Javassist提供了两个级别的API：源级别和字节代码级别。如果用户使用源代码级API，则他们可以在不了解Java字节码规范的情况下编辑类文件。整个API仅使用Java语言的词汇进行设计。您甚至可以以源文本的形式指定插入的字节码。Javassist可以即时对其进行编译。另一方面，字节码级别的API允许用户像其他编辑器一样直接编辑类文件。

## Reading and writing bytecode
Javassist is a class library for dealing with Java bytecode. Java bytecode is stored in a binary file called a class file. Each class file contains one Java class or interface.
The class Javassist.CtClass is an abstract representation of a class file. A CtClass (compile-time class) object is a handle for dealing with a class file. The following program is a very simple example:
```java
ClassPool pool = ClassPool.getDefault();
CtClass cc = pool.get("test.Rectangle");
cc.setSuperclass(pool.get("test.Point"));
cc.writeFile();
```
该程序首先获得一个ClassPool对象，该对象使用Javassist控制字节码的修改。 ClassPool对象是代表类文件的CtClass对象的容器。 它按需读取用于构造CtClass对象的类文件，并记录构造的对象以响应以后的访问。 要修改类的定义，用户必须首先从ClassPool对象获得对表示该类的CtClass对象的引用。 ClassPool中的get（）用于此目的。 在上面显示的程序中，代表类test.Rectangle的CtClass对象是从ClassPool对象获得的，并将其分配给变量cc。 getDefault（）返回的ClassPool对象搜索默认的系统搜索路径。
  
From the implementation viewpoint, ClassPool is a **hash table of CtClass objects**, which uses the class names as keys. get() in ClassPool searches this hash table to find a CtClass object associated with the specified key. If such a CtClass object is not found, get() reads a class file to construct a new CtClass object, which is recorded in the hash table and then returned as the resulting value of get().
  
The CtClass object obtained from a ClassPool object can be modified (details of how to modify a CtClass will be presented later). In the example above, it is modified so that the superclass of test.Rectangle is changed into a class test.Point. This change is reflected on the original class file when writeFile() in CtClass() is finally called.
  
writeFile() translates the CtClass object into a class file and writes it on a local disk. Javassist also provides a method for directly obtaining the modified bytecode. To obtain the bytecode, call toBytecode():
···java
byte[] b = cc.toBytecode();
```
You can directly load the CtClass as well:
···java
Class clazz = cc.toClass();
```
toClass（）向当前线程请求上下文类加载器，以加载CtClass表示的类文件。 它返回一个代表加载的类的java.lang.Class对象。
  
### Defining a new class
To define a new class from scratch, makeClass() must be called on a ClassPool.
```java
ClassPool pool = ClassPool.getDefault();
CtClass cc = pool.makeClass("Point");
```
This program defines a class Point including no members. Member methods of Point can be created with factory methods declared in CtNewMethod and appended to Point with addMethod() in CtClass.

### Frozen classes
If a CtClass object is converted into a class file by writeFile(), toClass(), or toBytecode(), Javassist freezes that CtClass object. Further modifications of that CtClass object are not permitted. This is for warning the developers when they attempt to modify a class file that has been already loaded since the JVM does not allow reloading a class.
  
A frozen CtClass can be defrost so that modifications of the class definition will be permitted. For example,
```java
CtClasss cc = ...;
    :
cc.writeFile();
cc.defrost();
cc.setSuperclass(...);    // OK since the class is not frozen.
```
After defrost() is called, the CtClass object can be modified again.
如果将ClassPool.doPruning设置为true，则Javassist冻结该对象时，Javassist会修剪CtClass对象中包含的数据结构。 为了减少内存消耗，修剪会丢弃该对象中不必要的属性（attribute_info结构）。 例如，丢弃Code_attribute结构（方法主体）。 因此，修剪CtClass对象后，除方法名称，签名和注释外，方法的字节码不可访问。 修剪后的CtClass对象不能再次解冻。 ClassPool.doPruning的默认值为false。
To disallow pruning a particular CtClass, stopPruning() must be called on that object in advance:
```java
CtClasss cc = ...;
cc.stopPruning(true);
    :
cc.writeFile();                             // convert to a class file.
// cc is not pruned.
```
The CtClass object cc is not pruned. Thus it can be defrost after writeFile() is called.
  
### Class search path
The default ClassPool returned by a static method ClassPool.getDefault() searches the same path that the underlying JVM (Java virtual machine) has.**If a program is running on a web application server such as JBoss and Tomcat, the ClassPool object may not be able to find user classes**since such a web application server uses multiple class loaders as well as the system class loader.In that case, an additional class path must be registered to the ClassPool. Suppose that pool refers to a ClassPool object:
```java
pool.insertClassPath(new ClassClassPath(this.getClass()));
```
This statement registers the class path that was used for loading the class of the object that this refers to. You can use any Class object as an argument instead of this.getClass(). The class path used for loading the class represented by that Class object is registered.
  
You can register a directory name as the class search path. For example, the following code adds a directory /usr/local/javalib to the search path:
```java
ClassPool pool = ClassPool.getDefault();
pool.insertClassPath("/usr/local/javalib");
```
The search path that the users can add is not only a directory but also a URL:
```java
ClassPool pool = ClassPool.getDefault();
ClassPath cp = new URLClassPath("www.javassist.org", 80, "/java/", "org.javassist.");
pool.insertClassPath(cp);
```
This program adds "http://www.javassist.org:80/java/" to the class search path. This URL is used only for searching classes belonging to a package org.javassist. For example, to load a class org.javassist.test.Main, its class file will be obtained from:
> http://www.javassist.org:80/java/org/javassist/test/Main.class
  
Furthermore, you can directly give a byte array to a ClassPool object and construct a CtClass object from that array. To do this, use ByteArrayClassPath. For example,
```java
ClassPool cp = ClassPool.getDefault();
byte[] b = a byte array;
String name = class name;
cp.insertClassPath(new ByteArrayClassPath(name, b));
CtClass cc = cp.get(name);
```
The obtained CtClass object represents a class defined by the class file specified by b. The ClassPool reads a class file from the given ByteArrayClassPath if get() is called and the class name given to get() is equal to one specified by name.
  
If you do not know the fully-qualified name of the class, then you can use makeClass() in ClassPool:
```java
ClassPool cp = ClassPool.getDefault();
InputStream ins = an input stream for reading a class file;
CtClass cc = cp.makeClass(ins);
```
makeClass() returns the CtClass object constructed from the given input stream. You can use makeClass() for eagerly feeding class files to the ClassPool object. This might improve performance if the search path includes a large jar file. Since a ClassPool object reads a class file on demand, it might repeatedly search the whole jar file for every class file. makeClass() can be used for optimizing this search. The CtClass constructed by makeClass() is kept in the ClassPool object and the class file is never read again.
  
## ClassPool
A ClassPool object is a container of CtClass objects. Once a CtClass object is created, it is recorded in a ClassPool for ever. This is because a compiler may need to access the CtClass object later when it compiles source code that refers to the class represented by that CtClass.
  
例如，假设将新方法getter（）添加到表示Point类的CtClass对象。 后来，程序尝试编译源代码，包括在Point中对getter（）的方法调用，并将编译后的代码用作方法的主体，并将其添加到另一个Line类中。 如果代表Point的CtClass对象丢失，则编译器无法编译对getter（）的方法调用。 请注意，原始类定义不包括getter（）。 因此，为了正确地编译这样的方法调用，ClassPool必须在程序执行期间始终包含CtClass的所有实例。
  
### Avoid out of memory
This specification of ClassPool may cause huge memory consumption if the number of CtClass objects becomes amazingly large (this rarely happens since Javassist tries to reduce memory consumption in various ways). To avoid this problem, you can explicitly remove an unnecessary CtClass object from the ClassPool. If you call detach() on a CtClass object, then that CtClass object is removed from the ClassPool. For example,
```java
CtClass cc = ... ;
cc.writeFile();
cc.detach();
```
You must not call any method on that CtClass object after detach() is called. However, you can call get() on ClassPool to make a new instance of CtClass representing the same class. If you call get(), the ClassPool reads a class file again and newly creates a CtClass object, which is returned by get().
  
Another idea is to occasionally replace a ClassPool with a new one and discard the old one. If an old ClassPool is garbage collected, the CtClass objects included in that ClassPool are also garbage collected. To create a new instance of ClassPool, execute the following code snippet:
```java
ClassPool cp = new ClassPool(true);
// if needed, append an extra search path by appendClassPath()
```
这将创建一个ClassPool对象，其行为与ClassPool.getDefault（）返回的默认ClassPool相同。 请注意，ClassPool.getDefault（）是为方便起见而提供的单例工厂方法。 尽管它保留了一个ClassPool实例并重用了它，但它以与上面所示相同的方式创建了一个ClassPool对象。 getDefault（）返回的ClassPool对象没有特殊作用。 getDefault（）是一种便捷方法。
  
Note that new ClassPool(true) is a convenient constructor, which constructs a ClassPool object and appends the system search path to it. Calling that constructor is equivalent to the following code:
```java
ClassPool cp = new ClassPool();
cp.appendSystemPath();  // or append another path by appendClassPath()
```
  
### Cascaded ClassPools
**If a program is running on a web application server,**creating multiple instances of ClassPool might be necessary; an instance of ClassPool should be created for each class loader (i.e. container). The program should create a ClassPool object by not calling getDefault() but a constructor of ClassPool.
  
Multiple ClassPool objects can be cascaded like java.lang.ClassLoader. For example,
```java
ClassPool parent = ClassPool.getDefault();
ClassPool child = new ClassPool(parent);
child.insertClassPath("./classes");
```
If child.get() is called, the child ClassPool first delegates to the parent ClassPool. If the parent ClassPool fails to find a class file, then the child ClassPool attempts to find a class file under the ./classes directory.
  
If child.childFirstLookup is true, the child ClassPool attempts to find a class file before delegating to the parent ClassPool. For example,
```java
ClassPool parent = ClassPool.getDefault();
ClassPool child = new ClassPool(parent);
child.appendSystemPath();         // the same class path as the default one.
child.childFirstLookup = true;    // changes the behavior of the child.
```
  
### Changing a class name for defining a new class
A new class can be defined as a copy of an existing class. The program below does that:
```java
ClassPool pool = ClassPool.getDefault();
CtClass cc = pool.get("Point");
cc.setName("Pair");
```
This program first obtains the CtClass object for class Point. Then it calls setName() to give a new name Pair to that CtClass object. After this call, all occurrences of the class name in the class definition represented by that CtClass object are changed from Point to Pair. The other part of the class definition does not change.
  
Note that setName() in CtClass changes a record in the ClassPool object. From the implementation viewpoint, a ClassPool object is a hash table of CtClass objects. setName() changes the key associated to the CtClass object in the hash table. The key is changed from the original class name to the new class name.
  
Therefore, if get("Point") is later called on the ClassPool object again, then it never returns the CtClass object that the variable cc refers to. The ClassPool object reads a class file Point.class again and it constructs a new CtClass object for class Point. This is because the CtClass object associated with the name Point does not exist any more. See the followings:
```java
ClassPool pool = ClassPool.getDefault();
CtClass cc = pool.get("Point");
CtClass cc1 = pool.get("Point");   // cc1 is identical to cc.
cc.setName("Pair");
CtClass cc2 = pool.get("Pair");    // cc2 is identical to cc.
CtClass cc3 = pool.get("Point");   // cc3 is not identical to cc.
```
cc1 and cc2 refer to the same instance of CtClass that cc does whereas cc3 does not. Note that, after cc.setName("Pair") is executed, the CtClass object that cc and cc1 refer to represents the Pair class.
  
The ClassPool object is used to maintain one-to-one mapping between classes and CtClass objects. Javassist never allows two distinct CtClass objects to represent the same class unless two independent ClassPool are created. This is a significant feature for consistent program transformation.
  
To create another copy of the default instance of ClassPool, which is returned by ClassPool.getDefault(), execute the following code snippet (this code was already shown above):
```java
ClassPool cp = new ClassPool(true);
```
If you have two ClassPool objects, then you can obtain, from each ClassPool, a distinct CtClass object representing the same class file. You can differently modify these CtClass objects to generate different versions of the class.
  
## Renaming a frozen class for defining a new class
Once a CtClass object is converted into a class file by writeFile() or toBytecode(), Javassist rejects further modifications of that CtClass object. Hence, after the CtClass object representing Point class is converted into a class file, you cannot define Pair class as a copy of Point since executing setName() on Point is rejected. The following code snippet is wrong:
```java
ClassPool pool = ClassPool.getDefault();
CtClass cc = pool.get("Point");
cc.writeFile();
cc.setName("Pair");    // wrong since writeFile() has been called.
```
To avoid this restriction, you should call getAndRename() in ClassPool. For example,
```java
ClassPool pool = ClassPool.getDefault();
CtClass cc = pool.get("Point");
cc.writeFile();
CtClass cc2 = pool.getAndRename("Point", "Pair");
```
If getAndRename() is called, the ClassPool first reads Point.class for creating a new CtClass object representing Point class. However, it renames that CtClass object from Point to Pair before it records that CtClass object in a hash table. Thus getAndRename() can be executed after writeFile() or toBytecode() is called on the the CtClass object representing Point class.
  
## Class loader
If what classes must be modified is known in advance, the easiest way for modifying the classes is as follows:
- Get a CtClass object by calling ClassPool.get(),
- Modify it, and
- Call writeFile() or toBytecode() on that CtClass object to obtain a modified class file.
  
If whether a class is modified or not is determined at load time, the users must make Javassist collaborate with a class loader. Javassist can be used with a class loader so that bytecode can be modified at load time. The users of Javassist can define their own version of class loader but they can also use a class loader provided by Javassist.
  
### The toClass method in CtClass
The CtClass provides a convenience method toClass(), which requests the context class loader for the current thread to load the class represented by the CtClass object. To call this method, the caller must have appropriate permission; otherwise, a SecurityException may be thrown.
  
The following program shows how to use toClass():
```java
public class Hello {
    public void say() {
        System.out.println("Hello");
    }
}

public class Test {
    public static void main(String[] args) throws Exception {
        ClassPool cp = ClassPool.getDefault();
        CtClass cc = cp.get("Hello");
        CtMethod m = cc.getDeclaredMethod("say");
        m.insertBefore("{ System.out.println(\"Hello.say():\"); }");
        Class c = cc.toClass();
        Hello h = (Hello)c.newInstance();
        h.say();
    }
}
```
Test.main() inserts a call to println() in the method body of say() in Hello. Then it constructs an instance of the modified Hello class and calls say() on that instance.
  
Note that the program above depends on the fact that the Hello class is never loaded before toClass() is invoked. If not, the JVM would load the original Hello class before toClass() requests to load the modified Hello class. Hence loading the modified Hello class would be failed (LinkageError is thrown). For example, if main() in Test is something like this:
```java
public static void main(String[] args) throws Exception {
    Hello orig = new Hello();
    ClassPool cp = ClassPool.getDefault();
    CtClass cc = cp.get("Hello");
        :
}
```
then the original Hello class is loaded at the first line of main and the call to toClass() throws an exception since the class loader cannot load two different versions of the Hello class at the same time.
  
**If the program is running on some application server such as JBoss and Tomcat, **the context class loader used by toClass() might be inappropriate.In this case, you would see an unexpected ClassCastException. To avoid this exception, you must explicitly give an appropriate class loader to toClass(). For example, if bean is your session bean object, then the following code:
```java
CtClass cc = ...;
Class c = cc.toClass(bean.getClass().getClassLoader());
```
would work. You should give toClass() the class loader that has loaded your program (in the above example, the class of the bean object).
  
toClass() is provided for convenience. If you need more complex functionality, you should write your own class loader.

### Class loading in Java
In Java, multiple class loaders can coexist and each class loader creates its own name space. Different class loaders can load different class files with the same class name. The loaded two classes are regarded as different ones. This feature enables us to run multiple application programs on a single JVM even if these programs include different classes with the same name.
 > Note: The JVM does not allow dynamically reloading a class. Once a class loader loads a class, it cannot reload a modified version of that class during runtime. Thus, you cannot alter the definition of a class after the JVM loads it. However, the JPDA (Java Platform Debugger Architecture) provides limited ability for reloading a class.
  
If the same class file is loaded by two distinct class loaders, the JVM makes two distinct classes with the same name and definition. The two classes are regarded as different ones. Since the two classes are not identical, an instance of one class is not assignable to a variable of the other class. The cast operation between the two classes fails and throws a **ClassCastException**.
  
For example, the following code snippet throws an exception:
```java
MyClassLoader myLoader = new MyClassLoader();
Class clazz = myLoader.loadClass("Box");
Object obj = clazz.newInstance();
Box b = (Box)obj;    // this always throws ClassCastException.
```
The Box class is loaded by two class loaders. Suppose that a class loader CL loads a class including this code snippet. Since this code snippet refers to MyClassLoader, Class, Object, and Box, CL also loads these classes (unless it delegates to another class loader). Hence the type of the variable b is the Box class loaded by CL. On the other hand, myLoader also loads the Box class. The object obj is an instance of the Box class loaded by myLoader. Therefore, the last statement always throws a ClassCastException since the class of obj is a different verison of the Box class from one used as the type of the variable b.
  
Multiple class loaders form a tree structure. Each class loader except the bootstrap loader has a parent class loader, which has normally loaded the class of that child class loader. Since the request to load a class can be delegated along this hierarchy of class loaders, a class may be loaded by a class loader that you do not request the class loading. Therefore, the class loader that has been requested to load a class C may be different from the loader that actually loads the class C. For distinction, we call the former loader the initiator of C and we call the latter loader the real loader of C.
> 感觉有点重要，译一下：**多个类加载器形成树结构。 除引导程序加载器之外的每个类加载器都有一个父类加载器，该父类加载器通常已加载该子类加载器的类。 由于可以沿着类加载器的层次结构委派加载类的请求，因此类加载器可以通过不请求类加载的类加载器来加载类。 因此，已请求加载类C的类加载器可能与实际加载类C的加载器有所不同。为区别起见，我们将前者称为C的发起者，而将后者称为C的实际加载者。 **
  
Furthermore, if a class loader CL requested to load a class C (the initiator of C) delegates to the parent class loader PL, then the class loader CL is never requested to load any classes referred to in the definition of the class C. CL is not the initiator of those classes. Instead, the parent class loader PL becomes their initiators and it is requested to load them. The classes that the definition of a class C referes to are loaded by the real loader of C.
  
> 感觉有点重要，翻译一下**此外，如果类加载器CL请求加载类C（C的发起方）委托给父类加载器PL，则类加载器CL永远不会被请求加载类C的定义中引用的任何类。CL不是这些类的发起方。相反，父类加载器PL成为它们的发起程序，并被请求加载它们。C类的定义引用的类由C的实际加载程序加载。**
  
To understand this behavior, let's consider the following example.
```java
public class Point {    // loaded by PL
    private int x, y;
    public int getX() { return x; }
        :
}

public class Box {      // the initiator is L but the real loader is PL
    private Point upperLeft, size;
    public int getBaseX() { return upperLeft.x; }
        :
}

public class Window {    // loaded by a class loader L
    private Box box;
    public int getBaseX() { return box.getBaseX(); }
}
```
Suppose that a class Window is loaded by a class loader L. Both the initiator and the real loader of Window are L. Since the definition of Window refers to Box, the JVM will request L to load Box. Here, suppose that L delegates this task to the parent class loader PL. The initiator of Box is L but the real loader is PL. In this case, the initiator of Point is not L but PL since it is the same as the real loader of Box. Thus L is never requested to load Point.
  
Next, let's consider a slightly modified example.
```java
public class Point {
    private int x, y;
    public int getX() { return x; }
        :
}

public class Box {      // the initiator is L but the real loader is PL
    private Point upperLeft, size;
    public Point getSize() { return size; }
        :
}

public class Window {    // loaded by a class loader L
    private Box box;
    public boolean widthIs(int w) {
        Point p = box.getSize();
        return w == p.getX();
    }
}
```






