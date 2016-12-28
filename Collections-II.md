What are different implementations available?

List

      ArrayList
      LinkedList
      Vector *

Set

     HashSet
     LinkedHashSet
     TreeSet

Map

    HashMap
    LinkedHashMap
    TreeMap
    HashTable *

How to choose the collections?

**Duplicate entries are allowed**

Write once and read many times without insertions/deletions       - ArrayList (as accessed by index, its fast)
If we have more insertions/deletions                              - LinkedList (Uses more memory and slow)

**When you don't want duplicates**

Stores randomly  - HashSet

Insertion Oder   - LinkedHashSet

Sorted Order     - TreeSet

**When you have key value pairs**

Stores randomly  - HashMap

Insertion Oder   - LinkedHashMap

Sorted Order     - TreeMap

**Benefit of generics in Collections?**

If you try to add any element of other type it throws compile time error to avoid ClassCastException at Runtime

How to Remove Duplicates from ArrayList?

Its simple as we can store in any of the Set implementation classes as they don't allow duplicates. 	
	
					List<Integer> arraylist = new ArrayList<Integer>();
					arraylist.add(5);
					arraylist.add(7); // duplicate
					arraylist.add(7);
					arraylist.add(11);
					

					// LinkedHashSet will guaranteed the order and since it's set
					// it will not allow us to insert duplicates.

					Set<Integer> arraylistWithoutDuplicates = new LinkedHashSet<Integer>(arraylist);
					
                                        arraylist.clear(); // copying elements but without any duplicates
					arraylist.addAll(arraylistWithoutDuplicates);
					System.out.println("list of arraylist without duplicates : " + arraylist);
			
				}
			}

When to use ArrayList and When to use LinkedList?

Convert Arrays to ArrayList and viceversa?

		List<String> stockList = new ArrayList<String>();
		stockList.add("stock1");
		stockList.add("stock2");
		
		String[] stockArr = new String[stockList.size()];
		stockArr = stockList.toArray(stockArr);
		
		for(String s : stockArr)
		    System.out.println(s); 
        


What is wrong with this conversion

     String [] stockArr1 = (String[]) stockList.toArray();		
     System.out.println(stockArr1);

Exception in thread "main" java.lang.ClassCastException: [Ljava.lang.Object; cannot be cast to [Ljava.lang.String;

     System.out.println(stockList.toArray());  -[Ljava.lang.Object;@15db9742]

     String [] stockArr2 = (String[]) stockList.toArray(new String[0]);
      System.out.println(stockArr2);  -[Ljava.lang.String;@6d06d69]
		for(String s : stockArr2)
		    System.out.println(s);
	

How does **Set **avoid storing duplicates?

Internal Implementation of each class





How does HashMap work?

What will happen if we put a key object in a HashMap which is already there?

if you put the same key again then it will replace the old mapping because HashMap doesn't allow duplicate keys. The Same key will result in the same hashcode and will end up at the same position in the bucket.

 Each bucket contains a linked list of Map.Entry object, which contains both Key and Value. Now Java will take the Key object from each entry and compare with this new key using equals() method, if that return true then value object in that entry will be replaced by new value.

How to use them?



When to use what?


**Concurrent Modification Exception**

         //* The following scenarios throws a java.util.ConcurrentModificationException. */ 


         1. Changing Internal Structure

          for(String key: map.keySet()) { 
               if(map.get(key) == 1) 
                    map.remove(key); 
          } 


         /**  The exception is thrown because we change the internal structure of the HashMap by 
         removing an existing key,  while we iterating over it. **/

        2.After the creation of an iterator
          
        Iterator<String> ite = list.iterator();
        list.remove(0);
     
        Valid removing - Using Iterators own remove method
        ite.next();
        ite.remove();


To know whether the collection is modified or not, they use an internal flag called modCount which is updated each time a collection is modified. Every time when an Iterator calls the next() method, it checks the modCount. If it finds the **modCount **has been updated after this Iterator has been created, it throws **ConcurrentModificationException**

Fail Safe 

Collection  - CopyOnWriteArrayList

Map   - ConcurrentHashMap
      
         ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<String, Integer>();
		// Adding elements to map
		map.put("ONE", 1);
		map.put("TWO", 2);
		map.put("THREE", 3);
		map.put("FOUR", 4);
		// Getting an Iterator from map
		Iterator<String> it = map.keySet().iterator();
		while (it.hasNext()) {
			String key = (String) it.next();
			System.out.println(key + " : " + map.get(key));
			map.put("FIVE", 5); // This will not be reflected in the Iterator
		}



Now that you have seen the concurrent modification exception, Can you tell me what will happen if we modify a collection?
         
        // Let us now modify the string and string builder ArrayList and see if we get any exception.

        List<String> lst = new ArrayList<String>();
		lst.add("a");
		lst.add("b");
		lst.add("c");
		System.out.println(lst); // [a, b , c]

		for (String str : lst) {
			str += "change!";       // cannot modify "immutable" objects
		}
		System.out.println(lst); // [a, b , c]

		List<StringBuilder> lstt = new ArrayList<StringBuilder>();
		lstt.add(new StringBuilder("a"));
		lstt.add(new StringBuilder("b"));
		lstt.add(new StringBuilder("c"));
		System.out.println(lstt); // [a, b ,c ]

		for (StringBuilder sb : lstt) {
			sb.append("d"); // [a, b , cd]
		}
	      }


        Map<String, String> myMap = new HashMap<String, String>();
		myMap.put("1", "1");
		myMap.put("2", "2");
		myMap.put("3", "3");

		Iterator<String> it1 = myMap.keySet().iterator();
		while (it1.hasNext()) {
			String key = it1.next();
			if (key.equals("2")) {
				myMap.put("2", "4");
			}
			System.out.println("Map Value:" + myMap.get(key));
		}


**Synchronized Collections**


         Map myMap = Collections.synchronizedMap (myMap);
         List myList = Collections.synchronizedList (myList); 


**User defined key class for storing objects in the Hashmaps or Hashtables, what methods do you**
**have to provide or override (i.e. method overriding)**

You should override the equals() and hashCode() methods from the Object class

You must override hashCode() in every class that overrides equals(). Failure to do so will result in a violation of the general contract for Object.hashCode(), which will prevent your class from functioning properly in conjunction with all hash-based collections, including HashMap, HashSet, and Hashtable.


If two objects have the same hashcode then they are NOT necessarily equal. Otherwise you will have discovered the perfect hash function. 
But the opposite is true - if the objects are equal ,then they must have the same hashcode.




Source: https://www3.ntu.edu.sg/home/ehchua/programming/java/J5c_Collection.html
