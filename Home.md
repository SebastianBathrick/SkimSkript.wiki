## What is SkimSkript?
SkimSkript is an experimental interpreted language meant to explore different syntactical possibilities. It features flexible, forgiving syntax and enforced typing with runtime coercion, allowing users to write in C-style braces, Python-like keywords, or even natural-language pseudocode. SkimSkript adapts to the programmer — not the other way around.

With support for multiple syntactic styles, programmers can experiment with reference parameters, recursion, and procedural logic without being boxed into rigid syntax rules or overwhelmed by compiler errors.

### Programmer Freedom
Would you like to stick to something more reminiscent of the **C family of languages**? You can!
```csharp
int i = 1;

while(i <= 100)
{
    if(i % 15 == 0)
		print("FizzBuzz");
    else if(i % 3 == 0)
		print("Fizz");
    else if(i % 5 == 0)
		print("Buzz");
    else
		print(i);
	
 i = i + 1;
}
```

Maybe you want to mix in a little **Pythonic** syntax:
```python
def int factorial(int n):
    if n == 0:
		return 1
    else:
		return n * factorial(n - 1)

	print(factorial(5))  # Output: 120
```

You may want something more **verbose, academic, or closer to written English**. In that case, SkimSkript has got you covered:   
```
Declare int iterator as 1.
 
Run print("Please enter a number to find its square root:").
Declare integer input as value of read().

Invoke print:("Square root" plus value of SquareRoot(input))

Define integer function SquareRoot(integer number):
{
	Declare integer odd as 1. Declare integer count as 0.
	
	Repeat while number is at least 0:
	{
		 Set number to number minus odd.
		 Set odd to odd plus 2. 
		 Set count to count plus 1.
	}

	Give back count minus 1.
}
```