The JUnit testing framework is a unit testing API for java unit testing. In a TDD(Test Driven Development), we first write a test case and then start the coding. This would ensure less defects as compared to the conventional unit testing after development.

**Setup**



**Running**

* TestCase
* TestSuite (composite of Tests)
* TestFailure
* TestResult (results of executing a test case )
* TestRunner (running either TestCase or TestSuite )


Write a test class that extends TestCase
Compare the results using **assertEquals(expected,actual)**    (assertEquals() ; assertTrue() ; assertFalse() )

To run our testcase in textual runner [junit.textui.TestRunner] , we can use the below command
Java junit.textui.TestRunner TestMathematics
It displays OK if all tests have passed else failure messages in case of failures.



**java.lang.NoClassDefFoundError in junit even after adding to classpath?**

* Right click your project in Package Explorer > click Properties
* go to Java Build Path > Libraries tab
* click on 'Add Library' button
* select JUnit
* click Next.


