## 3. ) Data Types

- ### 3.1 ) Integers
	Whole numbers that truncate (drop/get rid of) digits to the right of the decimal point (without rounding.) The data type can be written as ```int``` or ```integer```. Literals can be purely digits or a negative sign followed by digits. Examples: ```29```, ```5```, and ```-300```.

- ### 3.2 ) Floating-Points
	Numbers with digits to the right of a single decimal point. The data type can be written as ```float``` or ```floating point```. The literals are an optional negative sign followed by one or more digits, a single decimal, and trailing digit(s). Examples: ```1.0```, ```432.992```, and ```-32.12```.

- ### 3.3 ) Booleans
	True or false values. The data type can be written as ```bool``` or ```boolean```. The literals are either ```true``` or ```false```.

- ### 3.4 ) Strings
	Stored text that can be appended to, printed, or read in through user input. The data type can be written as ```string``` The literals are characters enclosed in double parenthesis. Example: ```"This is a string literal!"```

## 4. ) Variables
SkimSkript contains scoped variables declared in top-level, function, or control structure blocks.

- ### 4.1 ) Identifiers
	Identifiers are tokens at least one character long that start with an alphabetic character. Following the first character can be digits or alphabetic characters until whitespace. **Identifiers ARE case sensitive.**

	- ```a``` -->Valid identifier
	- ```myVar2``` --> Valid identifier
	- ```2Var``` --> Invalid identifier
	- ```My Var``` --> Two seperate identifiers

- ### 4.2 ) Variable Declarations
	You can declare variables by identifying a type and, optionally, an initial value.

	 - #### Verbose
		```csharp
		declare integer myVariable as 10
		```
	- #### Brief
		```csharp
		float myVariable2 = 10
		```
	- #### Mix
		```bash
		int myVariable3 as 10
		declare int myVariable4 = 10
		integer myVariable5 = 50
		declare string myVariable6
		```

- ### 4.3 ) Variable Assignments
	Variables can be initialized during declaration or reassigned after. 
	
	**Note:** Values assigned to a variable will be coerced to be the variable type. If the coercion is invalid, an exception will be thrown.

	- #### Verbose
		```python
		declare string myString1 as "Uses 'as' to initialize variable during declaration"
		set myString2 to "Uses 'set', identifier, and 'to'"
		```
	- #### Brief
		```csharp
		bool myBool = false
		myBool = true
		```
	- #### Mix
		```csharp
		 float myFloat
		 set myFloat = 20.0
		    
		 int myInt as 5
		 myInt to myFloat
		```
  
- ### 4.4 ) Variable Scopes
 	- #### Global Scope
		Variables declared on the top level are considered global. So you can access the variable from anywhere (including functions.))

		```python
		string globalVar = "I can be accessed anywhere after my declaration!"
		ModifyGlobalVar()
		print(globalVar) # Output: I was modified by a function!!!
		
		def ModifyGlobalVar()
		{
			globalVar = "I was modified by a function!!!"
		}
		```
 
	- #### Local Scope
		Variables declared in a function body are only accessible within that body (the function's block and nested blocks). Similarly, parameters of a function are only accessible within that function's body but are declared in the function definition.

		```python
		# Parameter "rightOperand" can only be used inside the block below
		def AddFiveAndPrint(int rightOperand) 
		{
			 #Variable "sum" can be used anywhere in this function after declaration
			 int sum = 5 + rightOperand
			    
			 if sum < 0
			 print("Sum was negative! Sum: " + sum)
			 else if sum == 0
			 print("Sum was not negative or positive! Sum: " + sum)
			 else
			 print("Sum was positive! Sum: " + sum)
			 print("x" + sum)
		}
		
		# Neither the parameter or variable above can be used here
		AddFiveAndPrint(20)
		```

	- #### Block Scope
		Inside control structure blocks, any variables declared are only to be accessed from that block or a nested block.

		```python
		print("Please enter a positive number to multiply by -1:")
		int userNumber = read()
		
		if userNumber >= 1
		{
			 # You can use "negativeProduct" in this block beyond the line below
			 int negativeProduct = userNumber * -1
			    
			 print("Product of your number and -1: " + negativeProduct)
			    
			 print("Want to see the product multiplied by -1 again? (y for yes):")
			
			 if read() == "y"
			 # negativeProduct can be accessed here as well
			 print("Product of the previous product and -1: " + negativeProduct * -1)
		}
		else
		 print("Error: Number entered was not positive")
		    
		```