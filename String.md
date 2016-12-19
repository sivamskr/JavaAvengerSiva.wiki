String Literal vs new operator

Difference between == and equals() method ?
  == is used to compare both primitive and objects while equals() is only used for objects comparison.
  "==" compare two objects based on memory reference
  Default implementation of equals provided in Object class is similar to "==" equality operator and return true if you are comparing   two references of same object. 

Immutable and how to make Immutable Class


* Stop modifying through inheritance :class as final so it can’t be extended
* Inaccessible variables: all fields private 
* Setting Values :initialize all the fields via a constructor and provide no setters

String vs StringBuilder vs String Buffer



Heap and stack memory


String pool and intern()

equals() method in String ? 
  Since java.lang.String class override equals method, It return true if two String object contains same content but == will only       return true if two references are pointing to same object.
  
  String personalLoan = new String("== and equals");
  String homeLoan = new String("== and equals");
       
  //since two strings are different object result should be false
  personalLoan == homeLoan;        # False

  //since strings contains same content , equals() should return true
  personalLoan.equals(homeLoan);   #True


