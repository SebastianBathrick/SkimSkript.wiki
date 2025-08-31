## What's Done Differently?
The SkimSkript interpreter utilizes no third-party libraries, so while it possesses the typical lexical analysis, AST parsing, and interpretation that many other tree interpreters have, it also has some quirks that enable its unique syntactic style.

### How Lexical Analysis Works
A prime example of this occurs during lexical analysis. After scanning the source code and creating lexemes, the lexer's evaluator feeds alphabetic lexemes into a trie structure. If a single alphabetic lexeme is a partial match for a phrase, the next lexeme is analyzed to check if it is part of that phrase as well. If a group of lexemes reaches a trie node containing a token type, those lexemes are grouped as a single token (assuming the following word does not continue a phrase). However, if a partial match does not result in a full match with subsequent lexemes, the system will backtrack, mark the first lexeme as an identifier, and initiate a new trie search with the second lexeme.

> ### First Search (at Trie Root):
> 
> "instead" (**Partial Match**) --> "else" (**STOP Invalid Phrase**) --> "if" (**Not Reached**)
> 
> ### Store First Lexeme:
> 
> "instead" becomes **Token of type Identifier**
> 
> ### Second Search (at Trie Root)
> 
> "else" (**Partial Match**) --> "If" (**Full Match**)
> 
> ### Store Full Phrase:
> 
> "else" & "if" becomes **Token of type ElseIf**

## Architecture Overview
The main components that drive SkimSkript are as follows:
- Lexer - Encapsulates, abstracts, and performs the lexical analysis previously mentioned to convert source code to tokens for parsing.
- Parser - Utilizes tokens to build an abstract syntax tree (AST) for interpretation.
- Interpreter -  Handles the execution of the program recursively traversing the AST to do so. Examples of what this component is responsible for include scope, coercion, and evaluating expressions, among others.
<img width="1414" height="621" alt="image" src="https://github.com/user-attachments/assets/91eefee7-0e36-49bd-9807-acd3f740403b" />