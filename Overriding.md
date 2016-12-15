*Overriding rules  - Access Modifiers*

You cannot reduce the visibility of a method

    class SuperClass {
	static void staticprint() {
		System.out.println("Super");
	}

	private void print() {
		System.out.println("Super");
	}

   }

    class SubClass extends SuperClass {
	static void staticprint() {
		System.out.println("Sub");
	}

	private void print() {
		System.out.println("Sub");
	}

}
