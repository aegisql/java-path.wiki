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
So, if you need to set a name for the "a" you have to write something like this:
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
the more job has to be done to keep the code safe and sound.

What if we can automate the process? With Java Path you can script the initialization in a declarative style.
```java
private B b = new B();
private PathUtils pathUtils = new PathUtils(B.class);

....
public void setNameService(String name) {
    pathUtils.applyValueToPath("getA.setName", b, "John");
}
```

So, JavaPath 

