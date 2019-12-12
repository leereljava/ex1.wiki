## Complex Function:

**public ComplexFunction (Operation op, function left,  function right):**

This  constructor gets 2 functions and operator

**public ComplexFunction ():**

empty constructor.

**public ComplexFunction (String op, function left,  function right):**

This constructor gets 2 functions and string operator.
 the function initfromstring convert it to an ENUM Operator.

**public ComplexFunction (Operation op):**

This  constructor gets only a operator(root)

**public ComplexFunction (function left):**

This constructor gets 1 function and  operator type of None.
	

**public ComplexFunction (function left ,function right):**

This constructor gets gets a 2 functions, and operator error because is illegal.

**public ComplexFunction (Operation op, function left):**

This constructor gets 1 function and  operator.

**public ComplexFunction (ComplexFunction CF):**

copy constructor

	
**public String toString():**

this method convert a complexfunction into a String and return the String.
	 
**public double f(double x):**

x - the number we will check the function value.
return - Recursion - The last value of the function in the order of constructing the complex function.
throws - if there is an attempt to divide it when the value of the function is 0.
	
**public function initFromString(String s):**

Receives String and returns complex function:
if no parentheses - polynomial is returned
if there are any brackets, break the string with balanced brackets and return:
from the first bracket to the comma - the left function
from the comma to the second bracket - the right function
	
**public function copy():**

Deep Copy from other ComplexFunction
	
**public void mul(function f1):**

Multiplier this complex function with the f1 complex function.
	
**public void div(function f1):**

divide this complex function with the f1 complex function.

	
**public void max(function f1):**

Compares the maximum this complex function with the f1 complex function.

**public void min(function f1):**

Compares the minimum this complex function with the f1 complex function.

**public void comp(function f1):**

Poses in the complex function: where it has the variable X
the f1 complex function.
this.f(f1(x)).

**public function left():**

Returns the left function of the complex function.
	
**public function right():**

Returns the right function of the complex function.
	
**public Operation getOp():**

Returns the Operation of the complex function
	
**public boolean equals(Object obj):**

check Equine between 2 objects of the same type
compare the object to be equal to a complex function
the test is performed within a range of certain values,
**The problem with the method equals is that it can only verify if two functions are equal at some sampling points.**
**Since we are dealing with continuous function, but the computer is discrete, we are subject to the sampling delta (or resolution) in between two samples of the function.**
**Practically, there can bee two function which are not equal, but in the point which we sample them they do, and the equal method could not differ them what so ever.**
**e.g: if we take the functions: f1(x)=1, f2(x)=sin(x), and we sample them at the points x=2*pi*N+pi/2, we will get equality, even though they are clearly not equal.**
	
## Private Function :
**private static ArrayList<String> parseInternal(String s):**
trim operation and outside parentheses	

**private static Operation getOpFromString(String s):**
Gets the operation from the string.

**private static String getStringFromOp(Operation oper):**
Gets String from the operation.
	