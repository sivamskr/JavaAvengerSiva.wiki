**Checked Exceptions**

    * Compile Time Exception

       *  IOException
       *  FileNotFoundException
       *  ParseException
       *  ClassNotFoundException
       *  CloneNotSupportedException
       *  InstantiationException
       *  InterruptedException
       *  NoSuchMethodException
       *  NoSuchFieldException 

**Unchecked Exceptions**

    * Run Time Exceptions 
    * Errors


     *  ArrayIndexOutOfBoundsException
     *  ClassCastException
     *  IllegalArgumentException
     *  IllegalStateException
     *  NullPointerException
     *  NumberFormatException
     *  AssertionError
     *  ExceptionInInitializerError
     *  StackOverflowError
     *  NoClassDefFoundError 



***

* **Casting**: ClassCastException
* **Arrays**: ArrayIndexOutOfBoundsException, NullPointerException
* **Collections**: NullPointerException, ClassCastException (if you're not using autoboxing and you screw it up)
* **IO**: java.io.IOException, java.io.FileNotFoundException, java.io.EOFException
* **Serialization**: java.io.ObjectStreamException (and its sub classes)
* **Threads**: InterruptedException, SecurityException, IllegalThreadStateException
* **Potentially common to all situations**: NullPointerException, IllegalArgumentException







