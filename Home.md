# JavaPath
JavaPath is a very simple inline script language and toolkit for deep Java object initialization.

_NOTE:_ This is an early pre-release version of JavaPath and documentation. Might not reflect the latest changes.
JavaPath syntax is also under development.

* [JavaPath](#javapath)
  * [Dependency.](#dependency)
  * [Formal syntax](#formal-syntax)
  * [What problems JavaPath solves?](#what-problems-javapath-solves)
  * [What is happening inside?](#what-is-happening-inside)
  * [Limitations](#limitations)
  * [Some terminology](#some-terminology)
  * [Syntax description](#syntax-description)
    * [Basics](#basics)
      * [Fields](#fields)
       * [Methods](#methods)
       * [Annotations](#annotations)
   * [Usages](#usages)

### Dependency. 
Check for latest version at the [Maven Repository](https://mvnrepository.com/artifact/com.aegisql/java-path)
```xml
<dependency>
    <groupId>com.aegisql</groupId>
    <artifactId>java-path</artifactId>
    <version>0.0.2</version>
</dependency>
```
The [README](https://github.com/aegisql/java-path/blob/master/README.md) file contains build instructions.

### Formal syntax
The latest version of the JavaPath syntax - [JavaPath.jjt](https://github.com/aegisql/java-path/blob/master/src/main/javacc/JavaPath.jjt)

### What problems JavaPath solves?
In message driven applications you often need to deliver some piece of information to a certain destination, 
which can be deeply hidden in a very complex data model. Practically speaking, this destination is a field,  container or setter method in a nested class hierarchy. Sender of the data is aware about this structure, but it can know nothing about it's state on the recipients side. To assign value to the desired field all intermediate fields must exist and all getters must return right non null values.

Let's consider an example:

We have the following class hierarchy. Class "B" has a field of class "A", which has a String field "name"
```java
class A {
    String name;
    public void setName(String name) {
        this.name = name;
    }
}

class B {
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
B b = new B();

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
B root = new B(); //Instance of the root object
JavaPath javaPath = new JavaPath(B.class); //JavaPath needs a root class to build the model

....
public void setNameService(String name) {
    javaPath.applyValueToPath("getA.setName", root, "John");
}
```

### What is happening inside?
JavaPath uses [Java Reflection API](https://www.oracle.com/technical-resources/articles/java/javareflection.html) to build a deep model of the root class. 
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
Parser splits the query into tokens separated by 'dots' and then consider every token as either a field or a method name in the call hierarchy.

### Limitations
Let's talk about limitations. JavaPath is a language for inline deep data instantiation. It has no controls, such as "if" or "for" operators in Java. [Almost] everything you can achieve by calling chained methods in Java can be also achieved by writing a JavaPath query. But, if you have to make any decision in the middle of this chain, it must be hidden inside a method call itself. Other limitation is the same why we not using call chaining in Java every time. If method calls must be parametrized, and those parameters are not trivial values, requiring some not trivial instantiation by themselves, then the chained call becomes a heavy and fragile construction we trying to avoid.

### Some terminology
* **The Path**. Dot delimited string where each element represents field, getter or setter methods 
that can be found in the actual Java call chain
* **Getters.** We call a _getter_ any method that returns any value other than 'void' or primitive type
* **Setters.** We call a _setter_ any method, regardless of return type and number of parameters. Thus, any getter can be a setter too.
* **Fields.** Think of a _field_ as about getter and setter method at the same place. Field can return value of itself and it can be assigned a value.

In the call path 

a<sub>0</sub>.a<sub>1</sub>...a<sub>n</sub>

All elements 

a<sub>0</sub>.a<sub>1</sub>...a<sub>n-1</sub>

must be getters, i.e. return some values of non-primitive types. The last element a<sub>n</sub>
is always a setter. Even if it returns any value it can be ignored.

## Syntax description
### Basics
#### Fields
***
```java
class A {
    String name;
}
```
path | description
--- | ---
```"name"``` | Most trivial use case. Access field of the root element by it's name.

Usage example:
```java
A a = new A();
JavaPath jp = new JavaPath(A.class);
jp("name", a, "John");
```
***
```java
class A {
    String name;
}
class B {
    A a;
}
```
path | description
--- | ---
```"a.name"``` | Root object of class 'B' contains field 'a' of class 'A', which has a field 'name'

Usage example:
```java
B b = new B();
JavaPath jp = new JavaPath(B.class);
jp("a.name", b, "John");
```
#### Methods
***
```java
class A {
    String name;
    public void setName(String name) {
        this.name = name;
    }
}
```
path | description
--- | ---
```"setName"``` | Use setter name without parentheses and parameters 
```"setName($)"``` | Use setter name with parentheses and value placeholder

Usage example:
```java
A a = new A();
JavaPath jp = new JavaPath(A.class);
jp("setName", a, "John");
```
#### Annotations
***
There are two annotations in the JavaPath library that helps manage names used in the path statements

Annotations can be applied to fields and methods
```java
//used to alternate name by which field or method is visible by the JavaPath
@Label("name"[,more names]) 

//excludes name from visibility. Helps to resolve name conflicts
@NoLabel
```
***
```java
class A {
    String name;
    @Label({"name","first_name"})
    public void setName(String name) {
        this.name = name;
    }
}
```
path | description
--- | ---
```"name"``` | "name" overlaps with corresponding field name. Labeled method will have priority over the field 
```"first_name"``` |  
```"setName"``` | Note that original name still can be used

Usage example:
```java
A a = new A();
JavaPath jp = new JavaPath(A.class);
jp("name", a, "John"); //JavaPath will call setName
```

***
```java
class A {
    StringBuilder stringBuilder = new StringBuilder();
    public void add(String str) {
        stringBuilder.append(str == null ? "N/A" : str);
    }
    @NoLabel
    public void add(Object val) {
        stringBuilder.append(val);
    }
}
```
path | description
--- | ---
```"add"``` | When null is a possible value, and JavaPath cannot make a choice between two methods with the same name then the @NoLabel annotation helps to exclude some conflicting methods from consideration 

Usage example:
```java
A a = new A();
JavaPath jp = new JavaPath(A.class);
jp.applyValueToPath("add", a, null);
```
***
### Usages
JavaPath is used in the [Conveyor project](https://github.com/aegisql/conveyor/wiki). The SimpleConveyor uses JavaPath as message labels to deliver values into a complex builder structure.
***
_Copyright (C) AEGIS DATA SOLUTIONS,LLC, 2020_

Author: Mikhail Teplitskiy
[LinkedIn Profile](https://www.linkedin.com/in/mikhail-teplitskiy-a0997b)

This software is free. Use it at your own risk. Feel free to copy and distribute it. Just keep copyright and author information. 
[The Apache Software License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.txt)
