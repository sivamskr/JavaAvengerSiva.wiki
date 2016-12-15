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

        Collection<String> collection = new ArrayList<>();
	    collection.add("a");
	    collection.add("b");
	    collection.add("c");
	    
	    Map<String, String> map = new HashMap<String, String>(); 
	    map.put("a", "x");
	    map.put("b", "y");
	    map.put("c", "z");



**Iterating through Elements**


**Removing Elements**
