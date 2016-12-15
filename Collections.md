In this section, let us see the basics of collections API.

The collection package is comprised of three things
* interfaces
* classes
* utilities


Collection is an interface while Collections is a class


**Collections **class consists many useful static methods


**How are values stored in collections?**  
Collections store reference of objects of any types. So  Primitive types are automatically converted to corresponding wrapper types(Auto boxing)

* boolean add/addAll
* boolean contains/containsALL
* int indexOf/lastIndexOf
* get
* remove
* set
* subList
* size
* isEmpty


> **Adding Elements**

Collection

  
***
    Collection<String> collection = new ArrayList<>();
	collection.add("a");
	collection.add("b");
	collection.add("c");    

***

Map

***
    Map<String, String> map = new HashMap<String, String>(); 
    map.put("a", "x");
    map.put("b", "y");
    map.put("c", "z");


***


> **Iterating through Elements**

Collection

      //classic for loop
      for (int i = 0; i < collection.length; i++) {
          type array_element = collection.get(index);
      }

      //enhanced for loop
      for (iterable_type iterable_element : collection) {

       }

      // Iterator hasNext()/next():
      for (Iterator iterator = collection.iterator(); iterator.hasNext();) {
          type type = (type) iterator.next();   
       }

      
Map
       
       
***
**key Set using For Each Loop**

       //1. Get the Key Set
       //2. for each key Set , get Values from key

       for (String key : map.keySet()) {
                System.out.println("key: " + key + " value: " + map.get(key));

       }

***
**key Set using For Iterator**

       //1. Get the Key Set
       //2. Iterate through the key Set
       //3. Get Values from key

       Set<String> keySet = map.keySet();       
       Iterator<String> keySetIterator = keySet.iterator();  
       while (keySetIterator.hasNext()) {
                String key = keySetIterator.next();       
                System.out.println("key: " + key + " value: " + map.get(key));
        }

***
**Entry Set using for each**
   
      Set<Map.Entry<String, String>> entrySet = map.entrySet();
      for (Entry entry : entrySet) {
          System.out.println("key: " + entry.getKey() + " value: " + entry.getValue());
       }
***
**Entry Set using iterator**

          Set<Map.Entry<String, String>> entrySet1 = map.entrySet();
          Iterator<Entry<String, String>> entrySetIterator = entrySet1.iterator();
          while (entrySetIterator.hasNext()) {
                Entry entry = entrySetIterator.next();
                System.out.println("key: " + entry.getKey() + " value: " + entry.getValue());
           }

***
      


> **Reversing Elements**



> **Sorting Element**

      // Comparison - Objects that are equal shall have the same hashCode
          boolean equals(Object o)
          int hashCode()

         Collections.sort()
         Comparable vs Comparator


> **Removing Elements**



> **Converting Arrays to List and List to Arrays**
   
    Converting List to Array
    String[] strArray2 = lst.toArray(new String[0]);

    Converting List to Array
     List<String> lst = Arrays.asList(strs);







