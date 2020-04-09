# JavaPath
JavaPath is a very simple inline script language and toolkit for deep Java object initialization.

### Dependency. 
Check for latest version at https://mvnrepository.com/artifact/com.aegisql/java-path
```xml
<dependency>
    <groupId>com.aegisql</groupId>
    <artifactId>java-path</artifactId>
    <version>0.0.2</version>
</dependency>
```

### Formal syntax
https://github.com/aegisql/java-path/blob/master/src/main/javacc/JavaPath.jjt

### What problems JavaPath solves?
In message driven applications you often need to deliver some piece of information to a certain destination, 
which can be deeply hidden in a very complex data model. Practically speaking, this destination is a field or container in a nested class hierarchy. Sender of the data is aware about this structure, but it can know nothing about it's state on the recipients side. To assign properly value to the desired field all intermediate fields must be properly instantiated, and all getters must return right non null values.

Let's consider an example:

We have the following class hierarchy. Class "B" has a field of class "A", which has a String field "name"
```java
public static class A {
    String name;
    public void setName(String name) {
        this.name = name;
    }
}

public static class B {
    A a;
    public void setA(A a) {
        this.a = a;
    }
    public A getA() {
        return a;
    }
}
```
If you need to set a name in the "a" field you have to write something like this:
```java
private B b = new B();

....
public void setNameService(String name) {
    if(b.getA() == null) {
        b.setA(new A());
    }
    b.getA().setName("John");
}
```
A bit of work for every data branch you have to support. And the longer the branch,
the more job has to be done to keep code safe and sound.

What if we can automate the process? With Java Path you can script the initialization in a declarative style.
```java
private B root = new B(); //Instance of the root object
private JavaPath javaPath = new JavaPath(B.class); //JavaPath needs a root class to build the model

....
public void setNameService(String name) {
    javaPath.applyValueToPath("getA.setName", root, "John");
}
```

### What is happening inside?
JavaPath uses Java Reflection API to build a deep model of the root class. 
JavaPath language should be easy to understand to any Java developer, because it resembles very much
traditional method or field call chaining in java. 
```java
//Java method chain call
b.getA().setName(name);
//identical JavaPath
"getA().setName($)"
//More:
//in JavaPath you can omit empty parentheses
"getA.setName"
//and, in many cases, you do not need any methods to reach the fields
"a.name"
```
