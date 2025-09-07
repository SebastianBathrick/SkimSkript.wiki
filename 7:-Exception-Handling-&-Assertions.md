Currently, debugging and analysis features are in their early stages and are bound to undergo significant changes
# 7.1 ) Assertions
Assertions can be written simply by using the keyword ```assert``` followed by a conditional expression.
```python
# Evaluates to true, and control will continue
assert 3 + 5 == 8
	
# Evaluates to false, and control will stop and the terminal will display an error
assert 3 + 5 == 7 
```
# 7.2 ) Try-Catch Statements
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

## Getting Exception Messages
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
# 7.3 ) Common Exceptions
## Syntax Error
As the SkimSkript interpreter parses each token, it does so for the most part sequentially, with the occasional small look-ahead. As this process takes place, tokens are expected in a particular order and need to match specific patterns. However, if any token violates these rules, it will result in an error being output to the terminal, and the SkimSkript source code will not be able to execute. This error will show the line & column in which the violation occurred,  the token type expected based on previous tokens up to that point, and what it received instead.

### Syntax Error Example
For example, if a programmer intended to write this integer variable declaration ```int myNum = 1```, but forgot the identifier, and instead wrote ```int = 1```, they could receive an error that looks like what's below.
#### Error Terminal Output
```
[Error]: [L4:C5] Expected identifier but got assignment operator.
Line 004 | int = 1
               ^
```
#### Error Terminal Screenshot
<img width="913" height="78" alt="image" src="https://github.com/user-attachments/assets/b0ab9b94-c65d-4aed-b306-f162e0546c9f" />
