**Class:**

It's a encapsulation of variables and methods into single entity which acts as a blueprint for the copies (objects) to be used further in the code.


**Object:**
Object(instance of a class) is an entity of a Class used for a specific purpose



***

      (Class)  reference = new  (constructor)

***


**ClassLoader in Java**


     Bootstrap ClassLoader - JRE/lib/rt.jar
     Extension ClassLoader - JRE/lib/ext or any directory denoted by java.ext.dirs
     Application ClassLoader - CLASSPATH environment variable

     It works on the principal of Delegation Hierarchy 




**Static class loading:**

Classes are statically loaded with Java’s “new” operator. 

            Class ref = new Class()

**Dynamic class loading:**
 
           Class.forName (String className); //static method which returns a Class 


**ClassNotFoundException Vs NoClassDefFoundError  (class is not found at run time)**

`When you loading dynamically using Class.forName() or loadClass() or findSystemClass() methods, we get ClassNotFoundException. This is a checked exception and compiler forces you to catch the exception.`


`When the class was available at compile time and not at run time, we get NoClassDefFoundError. This is an error and cannot be anticipated`



**Class**

* Normal Class   - Can only be public or default
* Nested Class   - Can be of any type  - public/private/protected/default
   + static
   + Non static (Inner)
      + Inside class
      + Inside Method
      + Anonymous


`class Outer {`
	`// private variable of the outer class`
	`private int num = 5;`

	`// Static Nested`
	`static class Inner {`
		`void msg() {`
			`System.out.println("Static Nested");`
		`}`
	`}`

	`// Class Local inner class`
	`public class ClassLocalInner {`
		`public int getNum() {`
			`System.out.println("This is classlocal inner");`
			`return num;`
		`}`
	`}`

	`// Method Local inner class`
	`void display() {`
		`class Local {`
			`void msg() {`
				`System.out.println("");`
			`}`
		`}`
		`Local l = new Local();`
		`l.msg();`
	`}`

`}`

`abstract class AnonymousInner {`
	`public abstract void mymethod();`
`}`

`/**`
 `* @author Sivakameswararao.M`
 `*`
 `*/`
`public class Demo {`

	`public static void main(String args[]) {`
		`// Instantiating the outer class`
		`Outer outer = new Outer();`

		`// Instantiating the inner class`
		`Outer.ClassLocalInner inner = outer.new ClassLocalInner();`

		`// Instantiating the static nested class`
		`Outer.Inner obj = new Outer.Inner();`
		`obj.msg();`

		`System.out.println(inner.getNum());`

		`// Anonymous inner`
		`AnonymousInner anonyinner = new AnonymousInner() {`
			`public void mymethod() {`
				`System.out.println("anonymous inner class");`
			`}`
		`};`
		`anonyinner.mymethod();`
	`}`
`}`
		
		     
Access modifiers
Non Access modifiers    
      
**When to use nested classes?**      
There are several  reasons for using nested classes, among them:
-It is a way of logically grouping classes that are only used in one place.
-It increases encapsulation.
-Nested classes can lead to more readable and maintainable code.
-Child to parent class connection is simpler as it visually illustrates the variables  and methods of each class

Inner classes are best for the purpose of logically grouping classes that are used in one-place. For example, if you want to create class which is used by ONLY enclosing class, then it doesn't make sense to create a separate file for that. Instead you can add it as "inner class"

As per javadoc: 
It is a way of logically grouping classes that are only used in one  place. It increases encapsulation. It can lead to more readable and maintainable code.



***

**Attributes**
static 
final 
abstract 
synchronized
volatile 
transient

***

**Methods**
static 
final 
abstract 
synchronized
volatile 
transient


***

**Blocks**



**static**

The static initializer block will be called **on loading of the class**, and will have no access to instance variables or methods. 


            private static final HashMap<String, String> MAP = new HashMap<String, String>();
            static {
               MAP.put("banana", "honey");
               MAP.put("peanut ", "jelly");
               MAP.put("rice", "beans"); 
             } 

The code in the "static" section(s) will be executed at class load time, before any instances of the class are constructed (and before any static methods are called from elsewhere). That way you can make sure that the class resources are all ready to use.

It's also possible to have non-static initializer blocks. Those act like extensions to the set of constructor methods defined for the class. They look just like static initializer blocks, except the keyword "static" is left off.


**When is it used**
it is often used to create static variables.

**Non-static/ init:**

The non-static initializer block on the other hand is created on object construction only, will have access to instance variables and methods, and will be called at the beginning of the constructor, after the super constructor has been called (either explicitly or implicitly) and before any other subsequent constructor code is called. I've seen it used when a class has multiple constructors and needs the same initialization code called for all constructors. Just as with constructors, you should avoid calling non-final methods in this block

       non-static block:
       {
            // Do Something...
        }

Gets called every time an instance of the class is constructed. The static block only gets called once, when the class itself is initialized, no matter how many objects of that type you create.

		class Parent {
			public Parent() {
				System.out.println("Parent Constructor");
			}
		
			static {
				System.out.println("Parent static block");
			}
		
			{
				System.out.println("Parent init block");
			}
		}
		
		public class Child extends Parent {
			{
				System.out.println("Child initi block");
			}
		
			static {
				System.out.println("Child static block");
			}
		
			public Child() {
				System.out.println("Child Constructor");
			}
		
			public static void main(String[] args) {
				System.out.println("Class Loaded");
				System.out.println("************************");
				new Child();
				System.out.println("************************");
				new Child();
		
			}
		}


The output of the above code will be

		Parent static block
		Child static block
		Class Loaded
		************************
		Parent init block
		Parent Constructor
		Child initi block
		Child Constructor
		************************
		Parent init block
		Parent Constructor
		Child initi block
		Child Constructor
