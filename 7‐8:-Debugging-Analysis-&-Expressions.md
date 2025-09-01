- ## 7. ) Debugging/Analysis
	Currently, debugging and analysis features are in their early stages and are bound to have significant changes
	- ### 7.1 ) Assertions
		Assertions can be written simply by using the keyword ```assert``` followed by a conditional expression.
		```python
	 	# Evaluates to true, and control will continue
	 	assert 3 + 5 == 8
	
	 	# Evaluates to false, and control will stop and the terminal will display an error
	 	assert 3 + 5 == 7 
	 	```
  	- ### 7.2 ) Try-Catch Statements
  	  	Try-catch statements start with a ```try``` and a block where the expected code runs. ```catch``` follows with its block afterwards. 

		Note: As of writing, user-defined exceptions have not been implemented, but are coming soon.
		```python
		try
		{
			# Throws a parsing exception if anything but a whole number is entered.
  	
			int myVariable = read("Please enter a whole number:")

  			# For example, if "hello" was entered, an exception would be thrown,
  			# because it is meant to be parsed as an integer
		}
		catch
		{
			print("Error: Only whole numbers can be entered")
		}
		```
		Optionally, by writing an identifier directly after the ```catch``` keyword you can access the exception message using the identifier (it's treated as a variable).
		```python
		try
		{
  			# Pretend "hello" was entered
			int myVariable = read("Please enter a whole number:")
		}
		catch message
		{
  			# Will print "'hello' string cannot be converted to integer"
			print(message)
		}
		```
  		Implicit blocks also work with try catch statements (i.e. no curly braces are needed for single statement blocks)
		```
  		try
  			int myVariable = read("Please enter a whole number:")
  		catch message
  			print(message)
  		```
- ## 8. ) Expressions
	- ### 8.1 ) Operator Precedence
	 	|  Precedence |  Operators |  Associativity |
		| ------------ | ------------ | ------------ |	
		| 1 | () |  N/A |
		| 2 | - (unary) | Right to Left
		| 3 | ^ (exponentiation) | Right to Left
		| 4 |  *, /, % |  Left to Right |
		| 5 | +, -  | Left to Right  |
		| 6 | <, <=, >, >=  | Left to Right  |
		| 7 | ==, !=  | Left to Right  |
		| 8 | && | Left to Right
		| 9 | \|\| | Left to Right
	- ### 8.2 ) Operator Aliases
		SkimSkript provides both symbolic and verbose versions of operators for maximum flexibility:

		| Symbol | Verbose |
		|--------|---------|
		| + | plus |
		| - | minus |
		| * | times, multiplied by |
		| / | divided by |
		| % | modulus, mod, remainder after dividing by |
		| ^ | raised to, to the power of |
		| > | exceeds, greater than |
		| < | is below, less than |
		| == | is |
		| != | is not |
		| >= | is at least, greater than or equal |
		| <= | is at most, less than or equal |
		| \|\| | or |
		| && | and |
		| ^^ | or just |