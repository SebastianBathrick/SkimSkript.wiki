# What's Done Differently?
The SkimSkript interpreter utilizes no third-party libraries, so while it possesses the typical steps lexical analysis, AST parsing, and interpretation that many other tree interpreters have, it also has some quirks that enable its unique syntactic style.

## How Lexeme Analysis Works
A prime example of unique interpreter design occurs during lexical analysis. After scanning the source code and creating lexemes, the [Lexer's Evaluator](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Evaluator.cs) feeds alphabetic lexemes into a trie structure composed of [CharacterNodes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/CharacterNode.cs). If a single alphabetic lexeme is a partial match for a phrase, the next lexeme is analyzed to check if it is part of that phrase as well. If a group of lexemes reaches a trie node containing a token type, those lexemes are grouped as a single token (assuming the following word does not continue a phrase). However, if a partial match does not result in a full match with subsequent lexemes, the system will backtrack, mark the first lexeme as an identifier, and initiate a new trie search with the second lexeme.

### 1. _**First Search (at Trie Root):**_
    "instead" (**Partial Match**) --> "else" (**STOP Invalid Phrase**) --> "if" (**Not Reached**)

### 2. _**Store First Lexeme:**_
    "instead" becomes **Token of type Identifier**
### 3. _**Second Search (at Trie Root):**_
    "else" (**Partial Match**) --> "If" (**Full Match**)
 
### 4. _**Store Full Phrase:**_ 
    "else" & "if" becomes **Token of type ElseIf**

# Architecture Overview
## [Lexer Class](https://github.com/SebastianBathrick/SkimSkript/blob/main/MainComponents/Lexer.cs)
Encapsulates, abstracts, and performs the lexical analysis to convert source code to [Tokens](https://github.com/SebastianBathrick/SkimSkript/blob/main/Tokens/Token.cs) and cache them in a [TokenContainer](https://github.com/SebastianBathrick/SkimSkript/blob/main/Tokens/TokenContainer.cs) that will be sent parsing.

#### The majority of lexical analysis is accomplished by two helper classes:

- ### [Scanner](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Scanner.cs)
    Processes input lines to generate [Lexemes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Lexeme.cs) for use in the evaluator. It identifies [LexemeTypes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/ScannerEnums.cs) (e.g., numeric, textual, operators) using character analysis and caches them in a [LexemeContainer](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/LexemeContainer.cs) object to be outputted. 

- ### [Evaluator](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Evaluator.cs)
    Processes Lexemes to generate and cache Tokens in a [TokenContainer](https://github.com/SebastianBathrick/SkimSkript/blob/main/Tokens/TokenContainer.cs) to be outputted. It includes functionality to build a reserved keyword trie composed of [CharacterNodes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/CharacterNode.cs), evaluate Lexemes, and handle multi-word tokens. 

## [Parser Class](https://github.com/SebastianBathrick/SkimSkript/blob/main/MainComponents/Parser.cs)
Utilizes tokens to build an abstract syntax tree (AST) composed of [Nodes](https://github.com/SebastianBathrick/SkimSkript/tree/main) for interpretation. 

#### Some major [Node](https://github.com/SebastianBathrick/SkimSkript/tree/main) types include:
- ### [ExpressionNode](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/ExpressionNodes/ExpressionNode.cs)
    Represents an expression with an operator, left and right operands used to model operations.
- ### [StatementNode](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/StatementNodes/StatementNode.cs)
    Abstract class that is meant to be the parent of all nodes that represent statements supported by the source language.

- ### [ValueNode](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/ValueNodes/ValueNode.cs)
    Abstract class used to dynamically store values and handle the coercion between various defined data types. Values can be those stored during runtime in variables, function returns, or literals.

- ### [BlockNode](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/Blocks/BlockNode.cs)
    Node representing a block containing nested statements.

- ### [CallableNode](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/CallableNodes/CallableNode.cs)
    Abstract class representing a node containing data associated with a subroutine. That data includes the subroutine's [IdentifierNode](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/IdentifierNode.cs), parameters it accepts, a return type, and whether or not it's variadic.

## [Interpreter](https://github.com/SebastianBathrick/SkimSkript/blob/main/MainComponents/Interpreter.cs)
Handles the execution of the program by recursively traversing the AST and utilizing its data. Examples of what this component is responsible for include scope, coercion, and evaluating expressions, among others.
## MainComponent Pipeline Diagram
The following is a diagram of the general architecture of the entire program. 
<img width="1520" height="437" alt="InterpreterDesign (6)" src="https://github.com/user-attachments/assets/fa7b5a69-53de-417a-8867-2a8c6d82acc1" />
