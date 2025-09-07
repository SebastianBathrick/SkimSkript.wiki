# [SkimSkriptCore Class](https://github.com/SebastianBathrick/SkimSkript/blob/main/SkimSkriptCore.cs)
Instantiates, caches, and exchanges data between the Lexer, Parser, and Interpreter to form a MainComponent pipeline. In essence, it's the middleman for each step from source code to execution.

# [MainComponent](https://github.com/SebastianBathrick/SkimSkript/blob/main/MainComponents/MainComponent.cs)
Base class for all primary components that perform the main functionality of the SkimSkript interpreter (Lexer, Parser, and Interpreter). This class features debugging functionality to help with development and debugging. This class also supports displaying optional execution times, object input, and object output in the form of console logs.

# [Lexer Class](https://github.com/SebastianBathrick/SkimSkript/blob/main/MainComponents/Lexer.cs)
Encapsulates, abstracts, and performs the lexical analysis to convert source code to [Tokens](https://github.com/SebastianBathrick/SkimSkript/blob/main/Tokens/Token.cs) and cache them in a [TokenContainer](https://github.com/SebastianBathrick/SkimSkript/blob/main/Tokens/TokenContainer.cs) that will be sent to parsing.

#### The majority of lexical analysis is accomplished by two helper classes:

### [_Scanner_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Scanner.cs)
Processes input lines to generate [Lexemes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Lexeme.cs) for use in the evaluator. It identifies [LexemeTypes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/ScannerEnums.cs) (e.g., numeric, textual, operators) using character analysis and caches them in a [LexemeContainer](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/LexemeContainer.cs) object to be output. 

### [_Evaluator_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Evaluator.cs)
Processes Lexemes to generate and cache Tokens in a [TokenContainer](https://github.com/SebastianBathrick/SkimSkript/blob/main/Tokens/TokenContainer.cs) to be output. It includes functionality to build a reserved keyword trie composed of [CharacterNodes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/CharacterNode.cs), evaluate Lexemes, and handle multi-word tokens. 
> [Read more about lexeme evaluation here](https://github.com/SebastianBathrick/SkimSkript/wiki/*-Unique-Interpreter-Design#textual-lexeme-evaluation).

# [Parser Class](https://github.com/SebastianBathrick/SkimSkript/blob/main/MainComponents/Parser.cs)
Utilizes tokens to build an abstract syntax tree (AST) composed of [Nodes](https://github.com/SebastianBathrick/SkimSkript/tree/main) for interpretation. 

#### Some major [Node](https://github.com/SebastianBathrick/SkimSkript/tree/main) types include:
### [_ExpressionNode_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/ExpressionNodes/ExpressionNode.cs)
Represents an expression with an operator, a left operand, and right operand used to model operations.

### [_StatementNode_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/StatementNodes/StatementNode.cs)
Abstract class that is meant to be the parent of all nodes that represent statements supported by the source language.

### [_ValueNode_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/ValueNodes/ValueNode.cs)
Abstract class used to dynamically store values and handle the coercion between various defined data types. Values can be those stored during runtime in variables, function returns, or literals.

### [_BlockNode_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/Blocks/BlockNode.cs)
Node representing a block containing nested statements.

### [_CallableNode_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/CallableNodes/CallableNode.cs)
Abstract class representing a node containing data associated with a subroutine. That data includes the subroutine's [IdentifierNode](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/IdentifierNode.cs), parameters it accepts, a return type, and whether or not it's variadic.

# [Interpreter Class](https://github.com/SebastianBathrick/SkimSkript/blob/main/MainComponents/Interpreter.cs)
Handles the execution of the program by recursively traversing the AST and utilizing its data.

#### This class is composed of the following helper classes:
### [_OperationInterpreter_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/Interpretation/OperationInterpreter.cs)
Provides methods for performing mathematical and comparison operations on nodes.
### [_ScopeManager_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/Interpretation/ScopeManager.cs)
Module that changes scope and retrieves in-scope values/references based on associated identifiers at runtime. 
### [_CoercionInterpreter_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/Interpretation/CoercionInterpreter.cs)
Provides methods for coercing nodes to different types and performing logical operations. 
## MainComponent Pipeline Diagram
The following is a diagram of the general architecture of the entire program. 
<img width="1520" height="380" alt="InterpreterDesign (6)" src="https://github.com/user-attachments/assets/fa7b5a69-53de-417a-8867-2a8c6d82acc1" />
