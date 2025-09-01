This section will go over major parts of each of the main components. 

#### THIS DOES NOT INCLUDE ALL CODE AND XML DOCS. THE REST CAN BE FOUND IN THE REPO MAIN BRANCH

# SkimSkriptCore Class
```csharp
/// <summary> Main class for the SkimSkript source language. </summary> 
/// <remarks> Handles the complete pipeline: lexical analysis, parsing, and interpretation.
/// Must be initialized before execution. </remarks>
public class SkimSkriptCore
```

```csharp
/// <summary> Executes the provided source code by tokenizing, parsing, and interpreting it. </summary>
/// <param name="sourceCode">Array of strings representing the source code to execute. Each string corresponds to a line of code.</param>
/// <returns>Exit code from the interpreted program execution.</returns>
/// <remarks> Returns SOURCE_CODE_ERROR (-1) on any lexer, parser, or runtime errors. </remarks>
public int Execute(string[] sourceCode)
{
    // Validate that all components have been properly initialized
    if (_lexer == null || _parser == null || _interpreter == null)
        throw new NullReferenceException(
            "SkimScriptCore instance's Initialize() was not called before Execute()");

    try
    {
        var tokens = _lexer.Execute(sourceCode);
        var treeRoot = _parser.Execute(tokens);
        var exitCode = _interpreter.Execute(treeRoot);

        if (_isDebugging)
            _monitoringLogger.Debug("Total Measured Time: {Amount} ms", GlobalClock.GlobalElapsedTime);

        return exitCode;
    }
    catch (RuntimeException ex)
    {
        var message = ex.Message;

        // Add statement context if available for better debugging
        if (ex.StatementNode != null)
            message += $"\n{StatementNode.ToString(ex.StatementNode, _lexer.Lexemes)}";

        _monitoringLogger.Error(message, ex.Properties);
        return ERROR_EXIT_CODE;
    }
    catch (SkimSkriptException ex)
    {
        // Handle token processing errors with dedicated logger
        _monitoringLogger.Error(ex.Message, ex.Properties);
        return ERROR_EXIT_CODE;
    }
}
```
# MainComponent Class
```csharp
internal abstract class MainComponent<T, Y> where T : notnull where Y : notnull
```
```csharp
public Y Execute(T componentInput)
{
    if (!_isDebugging)
        return OnExecute(componentInput);

    _logger?.Verbose("Input for {ClassName}: {Input}", _name, componentInput);
    _logger?.Debug("Starting {ClassName} execution timer", _name);
    _executionTimer?.Restart();

    _logger?.Debug("Executing {ClassName}", _name);
    var debugReturnData = OnExecute(componentInput);

    _executionTimer?.Stop();
    var elapsedTime = _executionTimer!.ElapsedMilliseconds;
    GlobalClock.AddToGlobalElapsedTime(elapsedTime);

    _logger?.Debug("{ClassName} executed in {ExecutionTime} ms", _name, elapsedTime);
    DisplayOutput(_name, debugReturnData);

    return debugReturnData;
}
```

```csharp
/// <summary>Coordinates lexeme scanning and evaluation to produce tokens.
/// Populates a <see cref="TokenManagement.TokenContainer"/> using input lines.</summary>
internal class Lexer : MainComponent<string[], TokenContainer>```