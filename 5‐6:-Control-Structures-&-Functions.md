## 5. ) Control Structures
- ### 5.1 ) Conditional Statements
	- #### If Statements 
		If statements work virtually the same as any other language, but you have the option to use the ```then``` keyword.
		
		```csharp
		if myCondition is true then
			print("myCondition is true")
			
		if myCondition2 is false
			print("myCondition2 is false")
		```
	
	- #### If-Else Statements
		If-else statements give you a choice of two different keywords to serve as "else." ```else``` and ```otherwise``` that can be used interchangably.
		
		```python
		# This can either be the verbose or brief "if." The interpreter will accept either.
		if myCondition is true 
			print("myCondition is true")
		else
			print("MyCondition is false")
			
		if myCondition2 is false
			print("myCondition2 is false")
		otherwise
			print("MyCondition2 is true")
		```
 
	- #### Else-If Statements
		Else-if statements have many variants to choose from. You can use ```else if```, ```elif```, ```instead if```, ```alternatively if```, and ```otherwise if```.
		
		```python
		print("Please pick a number from 0-5:")
		int userSelection = read()
		
		if userSelection is 0
			print("You selected 0")
		else if userSelection is 1 then # You can optionally use then at the end of any variant
			print("You selected 1")
		elif userSelection is 2
			print("You selected 2")
		instead if userSelection is 3
			print("You selected 3")
		alternatively if userSelection is 4
			print("You selected 4")
		otherwise if userSelection is 5
			print("You selected 5")
		else
			print("Selection outside of valid range")
		```
 
 - ### 5.2 ) Loops
	While loops provide three different syntactic options to choose from before your loop condition. ```while```, ```repeat while```, and ```repeat code while```.

	```python
	int iterator1 = 0
	
	while iterator1 < 5
	{
		iterator1 = iterator1 + 1
		print("iterator1: " + iterator1)
	}
	
	int iterator2 = 0
		
	repeat while iterator2 < 5
	{
		iterator2 = iterator2 + 1
		print("iterator2: " + iterator2)
	}
	
	int iterator3 = 0
		
	repeat code while iterator3 < 5
	{
		iterator3 = iterator3 + 1
		print("iterator3: " + iterator3)
	}
	```
 
- ### 5.3 ) Control Structure Blocks
	Control structures have two separate "types" or "styles" of blocks you can choose depending on your preference.

	- #### Explicit Blocks
		You can define an explicit block by an opening and closing curly brace (i.e., ```{``` and ```}```.) Explicit blocks can contain one or more statements. However, a block must be explicit if it includes more than one statement (as mentioned in the implicit blocks section).

		```python
		bool isRunning = true
		
		while isRunning is true
		{ 
			#Block with multiple statements
			print("Hello!")
			print("Want me to greet you again? y for yes")
			
			if read() is not "y"
			{ 
				#Block with a single statement
				isRunning = false
			}
		}
		```
	- #### Implicit Blocks
		If not defined by opening and closing curly braces, then the interpreter will treat an expected block as implicit. Unlike explicit blocks, only singular statements are allowed by the interpreter in implicit blocks.

		```python
		bool isRunning = true
		int iterator = 0
		
		
		print("What value do you want the iterator to reach from 1 to 1000?")
		int maxValue = read()
		
		if maxValue <= 1000 or maxValue >= 1
		 # Control structures can be a statement in implicit blocks as well
			while isRunning is true
			{ # A control structure inside an implicit block can itself use implicit or explicit blocks
				print("Iterator is " + iterator)
				if iterator is 5000:
					isRunning = false
				else
					iterator = iterator + 1
			}		
		```
  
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
	- #### print
		Outputs string arguments to the terminal (each argument prints to its own line)
		- Parameters: 0 or more string arguments
		- Returns: void
	- #### read
		Accepts keyboard input from the terminal, and optionally displays a prompt.
		- Parameters: 0 or 1 string argument to display as a prompt
		- Returns: string
       	- #### clear
		Clears all lines from the terminal.
		- Parameters: 0
		- Returns: void
