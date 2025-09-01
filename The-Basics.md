## 1. ) Comments
 - To comment, use the pound sign (i.e., ```#```) at the end of a line followed by your comment:

	```python
	# This is a comment
	```

## 2. ) Syntax Flexibility	
- ### 2.1 ) Symbols
	When it comes to non-alphabetic and non-numeric symbols, SkimSkript gives you quite a bit of leeway. You can use any symbol not on this table without interfering with your program.

	#### Reserved Symbols
	|+   | -  |*   | /  |%   | >  |
	| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
	|  < |=   | !=  |==   |&#124;&#124;   |&&   |
	| ^^  | "|
	
- ### 2.2 ) Float Period/Decimal Rules
	**Periods can affect your program if not used correctly.** Periods/decimals are used in floating-point numbers, but in most cases are ignored. 
	- Single float --> ```1.0``` --> Expected Syntax
	- Single float --> ```1.0...``` --> Extra periods are ignored
	- Single integer --> ```.1``` --> Floats start with digits
	- Two integers --> ```1..0``` --> Second periods are interpreted as trailing an int

- ### 2.3 ) Whitespace and Lines
	As long as there is at least a single space between alphabetic and numeric lexemes, the interpreter ignores spacing and break lines:
	```csharp
	    int      myVar =      20
	           myVar =        20
	    if(myVar 
	 ==        50) {print("My Variable is 50")}
	```

- ### 2.4 ) Keywords/Phrases
	SkimSkript keywords have some quirks:
	- **Only complete phrases and singular keywords are reserved.** Meaning using a single word from a reserved phrase is allowed as an identifier unless the whole phrase is present. For example, ```give back``` is reserved, but you can use ```give``` and ```back``` as variable names.
	- **Reserved words and phrases are NOT case-sensitive**. So, ```Give back``` , ```iF```, and ```INTEGER``` are all valid.

	#### Reserved Keywords
	
	|  run |  invoke |  return | true  | false  | if  |
	| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
	|  else |  elif |  otherwise | while  | def  |  ref |
	| declare  | set  | to  | as  | int  | integer  |
	|  float | bool  | boolean  |  string | is  |  or | 
	|  and | then  | minus  |  plus |   