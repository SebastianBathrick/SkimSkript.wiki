# [SkimSkriptCore Class](https://github.com/SebastianBathrick/SkimSkript/blob/main/SkimSkriptCore.cs)
Instantiates, caches, and exchanges data between the Lexer, Parser, and Interpreter to form a MainComponent pipeline. In essence, it's the orchestrator for each step from source code to execution.

***
<br>

# [MainComponent](https://github.com/SebastianBathrick/SkimSkript/blob/main/MainComponents/MainComponent.cs)
Base class for all primary components that perform the main functionality of the SkimSkript interpreter (Lexer, Parser, and Interpreter classes). This class features functionality to aid in the development and debugging of the SkimSkript interpreter, including features like displaying MainComponent inputs, outputs, and execution times in the terminal. Use <u>**--help**</u> as a command-line flag/argument for more information about MainComponent debugging.

***
<br>

# [Lexer Class](https://github.com/SebastianBathrick/SkimSkript/blob/main/MainComponents/Lexer.cs)
Performs lexical analysis to convert source code to [Tokens](https://github.com/SebastianBathrick/SkimSkript/blob/main/Tokens/Token.cs) and caches them in a [TokenContainer](https://github.com/SebastianBathrick/SkimSkript/blob/main/Tokens/TokenContainer.cs) that will be sent to the Parser.

## Helper Classes

### [_Scanner_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Scanner.cs)
Processes input lines to generate [Lexemes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Lexeme.cs) for use in the evaluator. It identifies [LexemeTypes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/ScannerEnums.cs) (e.g., numeric, textual, operators) using character analysis and caches them in a [LexemeContainer](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/LexemeContainer.cs) object for output. 

### [_Evaluator_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Evaluator.cs)
Processes Lexemes to generate and cache Tokens in a [TokenContainer](https://github.com/SebastianBathrick/SkimSkript/blob/main/Tokens/TokenContainer.cs) for output. It contains special functionality to handle keywords, alternative keywords, and [phrases](https://github.com/SebastianBathrick/SkimSkript/wiki/1%E2%80%902:-Comments-&-Syntax-Intricacies#24--keywordsphrases).

> [Click here to read about the difference between keywords and phrases.](https://github.com/SebastianBathrick/SkimSkript/wiki/1%E2%80%902:-Comments-&-Syntax-Intricacies#24--keywordsphrases)<br><br>
> [Click here to read more about lexeme evaluation.](https://github.com/SebastianBathrick/SkimSkript/wiki/*-Unique-Interpreter-Design#alphabetic-lexeme-evaluation).

***
<br>

# [Parser Class](https://github.com/SebastianBathrick/SkimSkript/blob/main/MainComponents/Parser.cs)
Utilizes tokens to build an abstract syntax tree (AST) composed of [Nodes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/Node.cs) for interpretation. 

## Major Node Classes
### [_ExpressionNode_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/ExpressionNodes/ExpressionNode.cs)
Abstract generic class representing an expression with an operator, a left operand, and a right operand, used to model operations.

### [_StatementNode_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/StatementNodes/StatementNode.cs)
Abstract class that serves as the parent of all nodes that represent statements.

### [_ValueNode_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/ValueNodes/ValueNode.cs)
Abstract class used to store values dynamically, declaring abstract methods that each child class must implement to define coercion rules. Values can be those stored during runtime in variables, function returns, or literals.

### [_BlockNode_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/Blocks/BlockNode.cs)
Node representing a block containing statements.

### [_CallableNode_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/CallableNodes/CallableNode.cs)
Abstract class representing a node containing data associated with a subroutine/function. That data includes the subroutine's [IdentifierNode](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/IdentifierNode.cs), parameters, return type, and whether it accepts variadic arguments. Child classes include [BuiltInFunctionNode](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/CallableNodes/BuiltInFunctionNode.cs) (for built-in functions with C#-written bodies) and [FunctionNode](https://github.com/SebastianBathrick/SkimSkript/blob/main/Nodes/CallableNodes/FunctionNode.cs) (for user-defined functions that use BlockNode bodies).

***
<br>

# [Interpreter Class](https://github.com/SebastianBathrick/SkimSkript/blob/main/MainComponents/Interpreter.cs)
Handles the execution of the program by recursively traversing the AST and utilizing its data.

## Helper Classes
### [_OperationInterpreter_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/Interpretation/OperationInterpreter.cs)
Provides methods for performing mathematical and comparison operations on Nodes.
### [_ScopeManager_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/Interpretation/ScopeManager.cs)
Module that changes scope and retrieves in-scope values/references based on associated identifiers at runtime. 
### [_CoercionInterpreter_](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/Interpretation/CoercionInterpreter.cs)
Provides methods for coercing nodes to different types and performing logical operations. 

***
<br>

# MainComponent Pipeline Diagram
The following is a diagram of the general architecture of the entire program. 
<img width="1520" height="380" alt="InterpreterDesign (6)" src="https://github.com/user-attachments/assets/fa7b5a69-53de-417a-8867-2a8c6d82acc1" />
