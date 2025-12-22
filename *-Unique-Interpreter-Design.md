The SkimSkript interpreter utilizes no third-party libraries, so while it possesses the typical steps of lexical analysis, AST parsing, and interpretation that many other tree interpreters have, it also has some quirks that enable its unique syntactic style.

# Alphabetic Lexeme Evaluation
A prime example of unique interpreter design occurs during lexical analysis. After scanning the source code and creating lexemes, the [Lexer's Evaluator](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Evaluator.cs) feeds alphabetic lexemes into a trie structure composed of [CharacterNodes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/CharacterNode.cs). If a single alphabetic lexeme is a partial match for a [phrase](https://github.com/SebastianBathrick/SkimSkript/wiki/1%E2%80%902:-Comments-&-Syntax-Intricacies#24--keywordsphrases), the next lexeme is analyzed to check if it is part of that phrase as well. If a group of lexemes reaches a trie node containing a token type, those lexemes are grouped as a single token (assuming the following word does not continue a phrase). However, if a partial match does not result in a full match with subsequent lexemes, the system will backtrack, mark the first lexeme as an identifier, and initiate a new trie search with the second lexeme.

### 1. First Search (at Trie Root):
    "instead" (**Partial Match**) --> "else" (**STOP Invalid Phrase**) --> "if" (**Not Reached**)

### 2. Store First Lexeme:
    "instead" becomes **Token of type Identifier**
### 3. Second Search (at Trie Root):
    "else" (**Partial Match**) --> "If" (**Full Match**)
 
### 4. Store Full Phrase:
    "else" & "if" becomes **Token of type ElseIf**

## [Trie Node Class](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/CharacterNode.cs)
```csharp
﻿using SkimSkript.Tokens;

namespace SkimSkript.LexicalAnalysis.Helpers
{
    /// <summary> Trie node for storing reserved keywords, supporting alphabetic characters 
    /// and whitespace, with an associated <see cref="TokenType"/>. </summary>
    public class CharacterNode
    {
        private const int MAX_CHILDREN = 27; //26 for alphabetic chars and 1 extra for whitespace.

        private CharacterNode[] _children = new CharacterNode[MAX_CHILDREN];
        private TokenType _tokenType = TokenType.Identifier;

        /// <summary> <see cref="TokenType"/> stored in node. </summary>
        /// <remarks> If the node represents the final char in reserved word(s) then this will be associated with
        /// that keyword. Otherwise, the value will be <see cref="TokenType.Identifier"/>. </remarks>
        public TokenType TokenType => _tokenType;

        /// <summary> Assigns presumably a <see cref="TokenType"/> associated with reserved word(s). </summary>
        public void AssignTokenType(TokenType tokenType) => _tokenType = tokenType;

        /// <summary> Adds child associated with the given lowercase alpha character so long as there isn't already one. </summary>
        public CharacterNode AddChild(char childChar) => (_children[childChar - 'a'] ??= new CharacterNode());

        /// <summary> Adds a child associated with a space in between reserved words that form a phrase. </summary>
        /// <remarks> Will be ignored if a child representing a space is already present. </remarks>
        public CharacterNode AddSpaceChild() => (_children[MAX_CHILDREN - 1] ??= new CharacterNode());

        /// <summary> Gets child associated with a given lowercase/uppercase alpha character so long as there is one. </summary>
        public CharacterNode? GetChild(char childChar) => _children[childChar < 'a' ? childChar - 'A' : childChar - 'a'];

        /// <summary> Gets child associated with a space so long as there is one. </summary>
        public CharacterNode? GetSpaceChild() => _children[MAX_CHILDREN - 1];
    }
}
```
## [Algorithm to Build Trie](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Evaluator.cs)
**(Subject to Change for Optimization or Serialization)**
```csharp
/// <summary>
/// Constructs trie that stores reserved words and their associated 
/// <see cref="TokenType"/>s. 
/// </summary>
private void BuildReservedWordsTrie()
{
    var reservedWords = SyntaxSpec.reservedWords;

    for (int i = 0; i < reservedWords.Length; i++)
    {
        CharacterNode navNode = _keywordTrieRoot;

        //For each char in a keyword add a node. Adding a special node if the char's a space.
        for (int j = 0; j < reservedWords[i].text.Length; j++)
            navNode = reservedWords[i].text[j] != ' ' 
                ? navNode.AddChild(reservedWords[i].text[j]) 
                : navNode.AddSpaceChild();

        //Assign the TokenType to the leaf node containing the last character of the keyword.
        navNode.AssignTokenType(reservedWords[i].key);
    }
}
```
## [Algorithm to Evaluate Alphabetic Lexemes](https://github.com/SebastianBathrick/SkimSkript/blob/main/Helpers/LexicalAnalysis/Evaluator.cs)
```csharp
/// <summary> 
/// Determines if a lexeme or a continuous group of lexemes form a reserved 
/// keyword/multi-word-token. 
/// </summary>
private TokenType EvaluateAlphabetic()
{
    var navNode = _keywordTrieRoot;

    var tokenType = TokenType.Identifier;
    var isEvaluationComplete = false;
    var undefinedLexemesVisited = 0;

    do
    {
        // Continue feeding characters until reaching the end of the lexeme or the search failed
        while (!isEvaluationComplete && Lexemes.TryGetLexemeChar(out var lexemeChar))
        {
            if(!char.IsAsciiLetter(lexemeChar)) 
                continue; // TODO: Find the Scanner bug that causes this case

            navNode = navNode?.GetChild(lexemeChar);

            // If null that means there was no node child associated with the char.
            isEvaluationComplete = navNode == null;
        }

        if (isEvaluationComplete)
            continue;

        // If we've arrived at a node with a non-identifier TokenType that is different from the last
        if (navNode!.TokenType != TokenType.Identifier && navNode.TokenType != tokenType)
        {
            tokenType = navNode.TokenType;
            undefinedLexemesVisited = 0;
        }

        // If this is part of a larger multi-word token there would be a space child node.
        navNode = navNode!.GetSpaceChild();
        var isPartialMatch = navNode != null;

        // Can the search continue and is the next lexeme alphabetic?
        if (isPartialMatch && Lexemes.TryPeekNextLexeme(out var nextType) && nextType == LexemeType.Alphabetic)
        {
            Lexemes.MoveToNextLexeme();
            undefinedLexemesVisited++;
        }
        else
            isEvaluationComplete = true;
    }
    while (!isEvaluationComplete);

    // Backtrack to lexemes that were visited a failed search
    Lexemes.BackTrackLexemes(undefinedLexemesVisited);

    // If the serach was successful return reserved word(s) TokenType, otherwise return Identifier.
    return tokenType;
}
```
***
[Find more technical information about the interpreter here](https://github.com/SebastianBathrick/SkimSkript/wiki/*-Architectural-Overview)

> [!NOTE]  
> More information will be added to this section soon...