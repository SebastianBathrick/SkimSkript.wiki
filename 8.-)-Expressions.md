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