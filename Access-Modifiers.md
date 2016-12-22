Access Modifiers

The use of modifiers goes to the core concepts of encapsulation, aka 'data hiding' in object-oriented development.You need the access modifiers in order to control the accessibility of the methods/members

**Variables**
Variables should never be public.That is the whole point of private/protected modifiers on them: to prevent direct access to the variables themselves.Attributes should never be public. If other objects need access to attributes, create getters and declare them as final  

**Methods**
You provide methods to manipulate variables.  A method has to be public in order to allow other programmers (or classes) access to that data.  But by using methods, you can control how a variable is manipulated.  Which is the entire point because you've hidden the details of the variable behind the method.  This is the fundamental concept of OO encapsulation.


**What is the difference between accessing a variable directly vs accessing via getter/setter?**

We have more control over the variable when we use a setter because inside method we can control the value like if value is negative simply assign 0 or if value is more than X throw exception.


                 > private < default  < protected < public


***

**Package 1 :** 

       package com.java.avenger.siva.one;

       public class SuperClass {

          private
          default
          protected
          public         

        }

        public class SubClass {
          default
          protected
          public 
        }
    

***

**Package 2 :** 

        package com.java.avenger.siva.two;
        
        public class PSubclass extends SuperClass {
           protected
           public 
        }

        public class OtherClass {
           public 
        }















