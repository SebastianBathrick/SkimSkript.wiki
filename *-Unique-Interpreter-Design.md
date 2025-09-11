The SkimSkript interpreter utilizes no third-party libraries, so while it possesses the typical steps lexical analysis, AST parsing, and interpretation that many other tree interpreters have, it also has some quirks that enable its unique syntactic style.

## Alphabetic Lexeme Evaluation
A prime example of unique interpreter design occurs during lexical analysis. After scanning the source code and creating lexemes, the [Lexer's Evaluator](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Evaluator.cs) feeds alphabetic lexemes into a trie structure composed of [CharacterNodes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/CharacterNode.cs). If a single alphabetic lexeme is a partial match for a phrase, the next lexeme is analyzed to check if it is part of that phrase as well. If a group of lexemes reaches a trie node containing a token type, those lexemes are grouped as a single token (assuming the following word does not continue a phrase). However, if a partial match does not result in a full match with subsequent lexemes, the system will backtrack, mark the first lexeme as an identifier, and initiate a new trie search with the second lexeme.

### 1. First Search (at Trie Root):
    "instead" (**Partial Match**) --> "else" (**STOP Invalid Phrase**) --> "if" (**Not Reached**)

### 2. Store First Lexeme:
    "instead" becomes **Token of type Identifier**
### 3. Second Search (at Trie Root):
    "else" (**Partial Match**) --> "If" (**Full Match**)
 
### 4. Store Full Phrase:
    "else" & "if" becomes **Token of type ElseIf**

***
[Find more technical information about the interpreter here](https://github.com/SebastianBathrick/SkimSkript/wiki/*-How-the-Interpreter-Works)

## MORE EXAMPLES AND EXPLANATIONS COMING SOON...