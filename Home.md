## What is SkimSkript?
SkimSkript is an experimental interpreted language meant to explore different syntactical possibilities. It features flexible, forgiving syntax and enforced typing with runtime coercion, allowing users to write in C-style braces, Python-like keywords, or even natural-language pseudocode. SkimSkript adapts to the programmer — not the other way around.

With support for multiple syntactic styles, programmers can experiment with reference parameters, recursion, and procedural logic without being boxed into rigid syntax rules or overwhelmed by compiler errors.

### Programmer Freedom
#### Would you like to stick to something more reminiscent of the <u>***C family of languages***</u>? You can!
```csharp
int Factorial(int number)
{
	if (number == 0 || number == 1)
	{
		return 1;
	}
	else
	{
		return number * Factorial(number - 1);
    }
}
```

#### Maybe you want to mix in a little <u>***Pythonic***</u> syntax:
```python
def int factorial(int number):
	if number == 0 or number == 1:
		return 1
	else:
		return number * factorial(number - 1)
```

#### You may want something more <u>***verbose***</u>, like a <u>***proof***</u>, or closer to <u>***written English***</u>. In that case, SkimSkript has got you covered:   
```
Define integer function f(Integer 'n') :
If n is 0 or n is 1 then return 1. Otherwise, return n multiplied by the value 
of f(n-1).
```

```python

# Multiple ways to declare variables "let", "declare-as", & more
let int i = 10
declare bool isRunning as true

# Blocks with braces & single line blocks without braces
while isRunning
	try {
		# Runtime coercion like a string to an integer
		int selectedNum = read("Please enter a whole number")

		# Recursive function calls
		int resultNum = Fibonacci(selectedNum)

		# String concatenation
		print("Fibonacci number for " + selectedNum + " is " + resultNum)

		#  Alt assignment syntax (currently all statements have alternate syntax)
		Set isRunning to the value of EnterNewNumber()
	}
	# Flexible spacing & line breaks
	raise print("Invalid input. please try again.") 

# Optional & alternate keywords w/ indifference to casing
Define int function Fibonacci(int number):
	# Optional keywords like "then" + verbose operators
	If number is at most 1 then return number.
    # Optional phrases like "the value of" (multi-word tokens)
	Otherwise, return the value of Fibonacci(number-1) plus Fibonacci(number-2).

# Single statement functions (no braces)
Define boolean function EnterNewNumber()
	read("Would you like to enter a new number? (y/n)") is 'y'

```