## 6. ) Functions
SkimSkript offers statically typed support for both user-defined and built-in functions.

- ### 6.1 ) Function Definitions
	- #### Brief
		A brief function definition begins with the keyword ```def```, followed by an optional ``` data type```, a case-sensitive ```identifier```, parentheses ```()``` (even if empty), and a ```block```.
	
		```python
		def NoReturnTypeFunction() { }
		
		def int IntFunction() { return 1 }
		
		def float FloatFunction() { return 1.0 }
		
		def string StringFunction() { return "Hello" }
		
		def bool BoolFunction() { return true }
		```

	- #### Verbose
		A verbose function definition starts with the keywords ```define function``` followed by an optional data-type, ```identifier```, parenthesis ```()``` (even if empty), and a block. 
		
		```javascript
		define function NoReturnTypeFunction()
		
		define integer function IntFunction() { give back 1 }
		
		define floating point function FloatFunction() { give back 1.0 }
		
		define string function StringFunction() { give back "Hello" }
		
		define boolean function BoolFunction() { give back true }
		```
	 - #### Mix
		And of course, you can combine the syntaxes.

		```python
		def integer GetMeaningOfLife() { give back 42 }
		
		define PrintHelloWorld() { print("Hello World") }
		
		define bool IsThisAFunction() { return true }
		
		def floating point function GetFloatValue() { give back 30.0 }
		```
  	- #### Implicit Blocks
  		Functions containing only one statement in their body do not require curly braces.
		```python
		def Greet(string name)
  			print("Hello " + name)

  		def int Sum(int left, int right) return left + right
  		```

- ### 6.2 ) Return Statements
	- #### Void Functions
		A function can exit at any point in its body using a return statement — either the keyword ```return``` or the phrase ```give back```. For void functions (functions that don't return a value), return statements are optional but can still be used for clarity or early exits.

		```python
		def ExitEarly()
		{
			# Immediately exits scope regardless of any remaining statements
			return
		
			# This statement can't be reached
			print("Nothing will be printed.") 
		}
		
		def ExitInNestedBlock()
		{
			if true
			{
				print("I'm going to return from inside a control structure!")
		
				# Even inside a nested block a return statement will exit
				# the function entirely when executed
				return
			}
		
			# Control normally could exit an if statement block after executing it,
			# but, because of the return, control exits the function inside the if block
			print("I can't be printed")
		}
		```

	- #### Value-Returning Function
		If a function is defined to return a value, it must use return or give back followed by an ```expression``` before exiting. That expression must match the declared return type or be coercible to it at runtime. If it doesn't, the interpreter will raise an error.

		```python
		def int ReturnOnePlusOne()
		{
			# Returns an integer value of 2
			return 1 + 1
		}
		
		def float ReturnMyVariable()
		{
			float myVar = 32.0
		
			# Returns value of variable which is the float 32.0
			return myVar
		}
		
		def float ReturnStringAsFloat()
		{
			# Coerces the string to a float value of 132.12
			return "132.12"
		}
		
		def int FailToReturnValue()
		{
			# Will throw an exception because the string does not match the pattern of an int
			return "This string literal cannot be coerced into an int"
		}
		```

- ### 6.3 ) Function Reference+Value Parameters
	Functions accept both statically typed pass-by-value and pass-by-reference parameters.

	- #### Pass-by-Value Parameters
		Parameter declarations appear inside the parentheses to the left of the identifier. A ```data type``` followed by an ```identifier``` denotes a pass-by-value parameter. To declare multiple parameters, repeat this pattern to the right of the first.

		```python
		def PrintString(int stringParameter) {
			print("String argument: " + stringParameter)
		}
		
		def int GetSum(int left int right) {
			return left + right
		}
		```
	- #### Pass-by-Reference Parameters
		Pass-by-reference parameters follow the same rules as pass-by-value, with one key difference: pass-by-reference declarations require the use of ```ref``` or ```reference to``` before the data type.

		```python
		def IncrementInts(ref int int1 ref int int2) {
			int1 = int1 + 1
			int2 = int2 + 1
		}
		
		def IncrementFloats(reference to float float1 reference to float float2) {
			float1 = float1 + 1
			float2 = float2 + 1
		}
		```
- ### 6.4 ) Function Calls
	To call a function, use its identifier followed by opening and closing parentheses. If it has parameters, list the expressions or identifiers you'd like to send as arguments inside the parentheses. If a parameter is passed by reference, the argument forwarded **must be an identifier** and must be labeled using ```ref``` or ```reference to```.

	- #### Brief
		```csharp
		PrintString("This is a string argument!")
		
		int myInt1 = 1
		int myInt2 = 2
		
		int sum = GetSum(myInt1 myInt2) + 5
		
		IncrementInts(ref myInt1 ref myInt2)
		```	
	 - #### Verbose
 		 Optionally, when calling a function outside an expression, you can use ```run``` before the identifier. Inside an expression, you optionally use ```value from```.
    
		```csharp
		run PrintString("This is a string argument!")
		
		int myInt1 = 1
		int myInt2 = 2
  		```
- ### 6.5 ) Built-In Functions
	A host of built-in (not user-defined) functions.

	Note: Built-in function identifiers ARE case-sensitive (soon to be changed.)
	- ### print
		Outputs string arguments to the terminal (each argument prints to its own line)
		- Parameters: 0 or more string arguments
		- Returns: void
	- ### read
		Accepts keyboard input from the terminal, and optionally displays a prompt.
		- Parameters: 0 or 1 string argument to display as a prompt
		- Returns: string
       	- ### clear
		Clears all lines from the terminal.
		- Parameters: 0
		- Returns: void