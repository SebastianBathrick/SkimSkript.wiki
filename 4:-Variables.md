SkimSkript contains scoped variables that can be declared in top-level, function, or control structure blocks.

### 4.1 ) Identifiers
Identifiers are tokens at least one character long and start with a letter. Trailing the first character can be digits or letters. **Identifiers ARE case sensitive** (subject to change.) Underscores will be available in the future.

- ```a``` --> Valid identifier
- ```myVar2``` --> Valid identifier.
- ```2Var``` --> Invalid identifier because variables cannot start with a digit.
- ```My Var``` --> Interpreted as two seperate identifiers.

### 4.2 ) Variable Declarations
You can declare variables by identifying a type and, optionally, an initial value.

#### Verbose
```csharp
declare integer myVariable as 10
let integer myVariable2 = 2180
```
#### Brief
```csharp
float myVariable2 = 10
```
#### Mix
```bash
int myVariable3 as 10
declare int myVariable4 = 10
integer myVariable5 = 50
declare string myVariable6
```

### 4.3 ) Variable Assignments/Initialization
Variables can be initialized during declaration, after declaration, and reassigned after initialization. 
	
**Note:** Values assigned/initialized to a variable will be coerced to be the variable type. If the coercion is invalid, an exception will be thrown. [Read more about variable assignment/initialization coercion here.](https://github.com/SebastianBathrick/SkimSkript/wiki/9:-Data-Type-Conversion#92--variable-assignmentinitialization-coercion)

#### Verbose
```python
declare string myString1 as "Uses 'as' to initialize variable during declaration"
set myString2 to "Uses 'set', identifier, and 'to'"
```
#### Brief
```csharp
bool myBool = false
myBool = true
```
#### Mix
```csharp
float myFloat
set myFloat = 20.0
    
int myInt as 5
myInt to myFloat
```
  
### 4.4 ) Variable Scopes
#### Global Scope
Variables declared on the top level (not inside a block) are considered global. So you can access these variables from anywhere (including functions).

```python
string globalVar = "I can be accessed anywhere after my declaration!"
ModifyGlobalVar()
print(globalVar) # Output: I was modified by a function!!!

def ModifyGlobalVar()
{
	globalVar = "I was modified by a function!!!"
}
```
 
#### Local Scope
Variables declared in a function body are only accessible within that body or nested bodies. The same logic applies to function bodies, and similarly, parameters are only accessible within that function's body, but are declared in the function definition.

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

#### Block Scope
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
 