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


**Adding Elements**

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


**Iterating through Elements**
Collection


Map
       
       
***

       //1. Get the Key Set
       //2. for each key Set , get Values from key

       for (String key : map.keySet()) {
                System.out.println("key: " + key + " value: " + map.get(key));

       }

***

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



      


**Reversing Elements**

**Sorting Element**


**Removing Elements**
