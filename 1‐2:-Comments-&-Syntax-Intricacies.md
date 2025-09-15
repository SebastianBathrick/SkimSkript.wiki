## 1. ) Comments
 - To comment, use the pound sign (i.e., ```#```) on a blank line or trailing code followed by your comment:

	```python
	# This is a comment
	```

## 2. ) Syntax Intricacies
- ### 2.1 ) Symbols
	When it comes to non-alphabetic and non-numeric symbols, SkimSkript gives you quite a bit of leeway. You can use any symbol not on this table without interfering with your program.

	#### Reserved Symbols
	|+   | -  |*   | /  |%   | >  |
	| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
	|  < |=   | !=  |==   |&#124;&#124;   |&&   |
	| ^^  | "|
	
- ### 2.2 ) Float Period/Decimal Rules
	**Periods can break your program if not used correctly.** Periods/decimals are used in floating-point numbers, but in most other cases are ignored. 
	- Single float --> ```1.0``` --> Expected Syntax for a float literal.
	- Single float --> ```1.0...``` --> Extra periods are ignored at the end of a float literal.
	- Single integer --> ```.1``` --> Floats must start with digits before the decimal or else they'll be treated as an integer (subject to change).
	- Two integers --> ```1..0``` --> If more than one decimal is present between two digits, then it will be interpreted as two separate integers.

- ### 2.3 ) Whitespace and Lines
	As long as there is at least a single space between alphabetic and numeric lexemes, the interpreter ignores any other whitespace and/or break lines:
	```csharp
	    int      myVar =      20
	           myVar =        20
	    if(myVar 
	 ==        50) {print("My Variable is 50")}
	```

- ### 2.4 ) Keywords/Phrases
    - #### Important Definitions
        Lone Keywords - Reserved tokens consisting of a single alphabetic lexeme/word.
        Phrases - Reserved tokens composed of two or more alphabetic lexemes/words.
    - #### Implications of Phrases
        "Why do I need to know the difference between a lone keyword and a phrase?" you may ask—the answer you might find handy. Alphabetic words/lexemes that don't match a lone keyword, but are a part of a phrase, can actually be valid identifiers and are not reserved. For example, let's say you create a variable called "greater" and initialize it to 2. Then you declare another variable named "less" and initialize it to 1. While "greater than" and "less than" are both phrases, "greater" and "less" themselves are only single words within phrases and are not lone keywords. As a result, both "greater" and "less" are valid identifiers.


	#### Reserved Keywords
	
	|  def |  define |  function | void | false  | if  | reference | ref | declare | as |
	| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
	|  set |  to |  int | float | bool | str |  integer | boolean | string | true |
    |  false |  run |  invoke | call | return | elif | else | otherwise | while | repeat |
    | passes | is | exceeds | or | and | then | plus | minus | times | modulus | 
    | mod | assert | try | catch
