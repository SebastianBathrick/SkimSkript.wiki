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
