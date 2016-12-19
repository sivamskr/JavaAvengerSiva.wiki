**Why am I getting a NoClassDefFoundError in Java?**

This is caused when there is a class file that your code depends on and it is **_present at compile time _**but not **_found at runtime_**. Look for differences in your build time and runtime classpaths


`java.lang.ClassNotFoundException` This exception indicates that the class was not found on the classpath. This indicates that we were trying to load the class definition, and the class did not exist on the classpath.


`java.lang.NoClassDefFoundError` This exception indicates that the JVM looked in its internal class definition data structure for the definition of a class and did not find it. This is different than saying that it could not be loaded from the classpath. Usually this indicates that we previously attempted to load a class from the classpath, but it failed for some reason - now we're trying to use the class again (and thus need to load it, since it failed last time), but we're not even going to try to load it, because we failed loading it earlier (and reasonably suspect that we would fail again). The earlier failure could be a ClassNotFoundException or an ExceptionInInitializerError (indicating a failure in the static initialization block) or any number of other problems. The point is, a NoClassDefFoundError is not necessarily a classpath problem


Is Java “pass-by-reference” or “pass-by-value”?
Java is always pass-by-value as the references are passed by value


What is a NullPointerException, and how do I fix it?
NullPointerExceptions are exceptions that occur when you try to use a reference that points to no location in memory (null) as though it were referencing an object. Calling a method on a null reference or trying to access a field of a null reference will trigger a NullPointerException.

