What are different implementations available?

* ArrayList
* LinkeList
* Vector *
* HashSet
* LinkedHashSet
* TreeSet
* HashMap
* LinkedHashMap
* HashTable *

**Benefit of generics in Collections?**

If you try to add any element of other type it throws compile time error to avoid ClassCastException at Runtime

How to Remove Duplicates from ArrayList?

			import java.util.ArrayList;
			import java.util.LinkedHashSet;
			import java.util.List;
			import java.util.Set;
			
			public class Demo {
				public static void main(String args[]) {
					// creating ArrayList with duplicate elements
					List<Integer> arraylist = new ArrayList<Integer>();
					arraylist.add(5);
					arraylist.add(7); // duplicate
					arraylist.add(7);
					arraylist.add(11);
					System.out.println("list of prime numbers : " + arraylist);
					// LinkedHashSet will guaranteed the order and since it's set
					// it will not allow us to insert duplicates.
					Set<Integer> arraylistWithoutDuplicates = new LinkedHashSet<Integer>(arraylist);
					arraylist.clear(); // copying elements but without any duplicates
					arraylist.addAll(arraylistWithoutDuplicates);
					System.out.println("list of arraylist without duplicates : " + arraylist);
			
				}
			}

When to use ArrayList and When to use LinkeList?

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



Source: https://www3.ntu.edu.sg/home/ehchua/programming/java/J5c_Collection.html
