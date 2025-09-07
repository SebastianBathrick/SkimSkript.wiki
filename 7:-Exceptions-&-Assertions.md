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

## Accessing Exception Messages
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

### Example
For example, if a programmer intended to write this integer variable declaration ```int myNum = 1```, but forgot the identifier, and instead wrote ```int = 1```, they could receive an error that looks like what's below.
#### Error Terminal Output
```
[Error]: [L4:C5] Expected identifier but got assignment operator.
Line 004 | int = 1
               ^
```
#### Error Terminal Screenshot
<img width="913" height="78" alt="image" src="https://github.com/user-attachments/assets/b0ab9b94-c65d-4aed-b306-f162e0546c9f" />

## Coercion Error
Coercion errors occur when the interpreter attempts to implicitly convert a value from its original type to a target type without the value being properly formatted and/or compatible. Coercion occurs at runtime when evaluating an expression; therefore, these errors can occur after the program has already started to execute code. [Read more about coercion here.](https://github.com/SebastianBathrick/SkimSkript/wiki/9:-Data-Type-Conversion)

To avoid unexpected behavior caused by unknown or unreliable values, it's highly recommended to make use of [try-catch statements](https://github.com/SebastianBathrick/SkimSkript/wiki/7:-Exceptions-&-Assertions#72--try-catch-statements). A good example of using try-catch statements to handle unknown values defensively is showcased in [7.2 Try-Catch Statements](https://github.com/SebastianBathrick/SkimSkript/wiki/7:-Exceptions-&-Assertions#72--try-catch-statements) in the first example.

### Example
This error is especially prevalent when coercing strings to other types. This code shows a mistake that results in a coercion error.'
```csharp
# Digits before the decimal in a myNumber  (i.e., 1.XXX)
int leadingDigits = 1

# What's after the leading digits in myNumber (i.e., XXX.2)
string trailing = ".2"

# Concatenate both variables as a string and convert them to a float 
float myNumber = leadingDigits + "." + trailing
```

**Note** that in the expression to initialize ```myNumber```, a decimal string literal ```"."``` is included to separate the two variables in the concatenated string. The problem is that the ```trailing``` string variable is already initialized to have a decimal as its first character. So the result of this concatenation will be a string containing ```"1..2"```. This string value cannot be coerced and parsed into a float, and as a result, a coercion error will occur during runtime on the final line. The error would be similar the one below.

#### Error Terminal Output
```
[Error]: "1..2" string cannot be converted to floating-point
Line 005| float myFloat = leadingDigits + "." + trailingDigits
```

