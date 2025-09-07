# What's Done Differently?
The SkimSkript interpreter utilizes no third-party libraries, so while it possesses the typical steps lexical analysis, AST parsing, and interpretation that many other tree interpreters have, it also has some quirks that enable its unique syntactic style.

## How Lexeme Analysis Works
A prime example of unique interpreter design occurs during lexical analysis. After scanning the source code and creating lexemes, the lexer's evaluator feeds alphabetic lexemes into a trie structure. If a single alphabetic lexeme is a partial match for a phrase, the next lexeme is analyzed to check if it is part of that phrase as well. If a group of lexemes reaches a trie node containing a token type, those lexemes are grouped as a single token (assuming the following word does not continue a phrase). However, if a partial match does not result in a full match with subsequent lexemes, the system will backtrack, mark the first lexeme as an identifier, and initiate a new trie search with the second lexeme.

1. _**First Search (at Trie Root):**_
> 
>"instead" (**Partial Match**) --> "else" (**STOP Invalid Phrase**) --> "if" (**Not Reached**)
> 
2. _**Store First Lexeme:**_
> 
>"instead" becomes **Token of type Identifier**
> 
2. _**Second Search (at Trie Root):**_
>
>"else" (**Partial Match**) --> "If" (**Full Match**)
> 
3. _**Store Full Phrase:**_
> 
>"else" & "if" becomes **Token of type ElseIf**

# Architecture Overview
## Lexer
Encapsulates, abstracts, and performs the lexical analysis previously mentioned to convert source code to tokens for parsing.
## Parser
Utilizes tokens to build an abstract syntax tree (AST) for interpretation.
## Interpreter
Handles the execution of the program by recursively traversing the AST and utilizing its data. Examples of what this component is responsible for include scope, coercion, and evaluating expressions, among others.
## Visual Diagram
The following is a diagram of the general architecture of the entire program. 
<img width="1520" height="637" alt="InterpreterDesign (6)" src="https://github.com/user-attachments/assets/fa7b5a69-53de-417a-8867-2a8c6d82acc1" />
