**Overriding**
If a subclass wants to give a specific implementation of a method in subclass, then we use the overriding concept to give specific implementation.

* Only method name and parameters are considered for overriding




**Overriding rules**


**1. private, static and final method can not be overridden in Java**
***
**Cannot override the final method from SuperClass**

		class SuperClass {
			final void print() {
				System.out.println("Super");
			}		
		}
		
		class SubClass extends SuperClass {
			public void print() {
				System.out.println("Super");
			}		
		}
***
**But You can use the same static/private methods(Re declare) in the sub classes**

	class SuperClass {
		static void staticprint() {
			System.out.println("Super");
		}
	}

	class SubClass extends SuperClass {
		static void staticprint() {
			System.out.println("Sub");
		}
	}

	class SuperClass {
		private void print() {
			System.out.println("Super");
		}
	}

	class SubClass extends SuperClass {
		private void print() {
			System.out.println("Super");
		}
	}

***       
**2.Cannot reduce the visibility of the inherited method from SuperClass**

	class SuperClass {
		public void print() {
			System.out.println("Super");
		}
	}

	class SubClass extends SuperClass {
		private void print() {
			System.out.println("Super");
		}
	}
***
**3.Instance method cannot override the static method from SuperClass**

	class SuperClass {
		static void staticprint() {
			System.out.println("Super");
		}
	}

	class SubClass extends SuperClass {
		void staticprint() {
			System.out.println("Sub");
		}
	}
***
**4.Static method cannot hide the instance method from SuperClass**

	class SuperClass {
		void staticprint() {
			System.out.println("Super");
		}
	}

	class SubClass extends SuperClass {
		static void staticprint() {
			System.out.println("Sub");
		}
	}
***
**5.When you increase the visibility through overriding, the super class reference cannot access the private methods**

			package com.java.avenger.siva;			
			public class Course {
				public static void main(String[] args) {
					SuperClass sc = new SubClass();
					// sc reference Cannot call the print()
				}
			}			
					
			class SuperClass {
				private void print() {
					System.out.println("Super");
				}
			}
			
			class SubClass extends SuperClass {
				public void print() {
					System.out.println("Super");
				}
			}
            
***
**6.Covariant Return Type**

It is possible to override method by changing the return type if subclass overrides any method whose return type is Non-Primitive but it changes its return type to subclass type

		class SuperClass {
			public SuperClass print() {
				System.out.println("Super");
				return null;
			}		
		}
		
		class SubClass extends SuperClass {
			@Override
			public SubClass print() {
				System.out.println("Super");
				return null;
			}		
		}

***
**7. Same or No Checked Exception but any Unchecked Exceptions Allowed***

* Subclass overridden method can declare same, subclass exception or no checked exception 
* It may happen that overriding method implementation may throw run time exception because of its implementation so any unchecked exceptions are allowed 


***

**Why is that we can't reduce the visibility but can increase it?**

			class Super {
				public void method() {
			
				}
			}
			
			class Sub extends Super {
				@Override
				protected void method() {
					// ...
				}
			}
			
			/*Suppose that you would  have another class, in another package, where you use these classes: */
			Super a = new Sub();
			
			// Should this be allowed or not?
			a.method();

      
To check whether a method call is allowed or not, the compiler looks at the type of the variable you call it on.  The type of the variable a is Super. But the actual object that a refers to is a Sub, and there the method is protected, so you would say it should not be allowed to call the method from an unrelated class outside the package. To solve this strange situation, it's made forbidden to make overridden methods less visible.

Note that the other way around (making a method more visible) doesn't lead to the same problem

***

**Is it good practice override methods with a higher visibility?**

One reason to do this is if you have a method you need to override elsewhere in your project and the current scope does not allow you to. Typically when using default instead of protected.

By creating a new sub class in the right package elsewhere in your project with revised scope, you can then create an anonymous class in your code where you need it as you are now allowed to override the troublesome method instead of having to do with reflection (which makes for quite unreadable code).

This is also a reason for library classes never to be final because then you cannot do things like this.
