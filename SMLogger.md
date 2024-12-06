# SMLogger

The SMLogger class provides static methods for logging messages in the Save System Wrapper.

## Methods

#### Log
```csharp
public static void Log(string message)
```
Description: Logs a message with the Debug.Log method.\
Parameters:\
&emsp;string message: The message to log.

#### LogWarning
```csharp
public static void LogWarning(string message)
```
Description: Logs a warning message with the Debug.LogWarning method.\
Parameters:\
&emsp;string message: The message to log.

#### LogError
```csharp
public static void LogError(string message)
```
Description: Logs an error message with the Debug.LogError method.\
Parameters:\
&emsp;string message: The message to log.

## Example Usage

Logging a Message
```csharp
using Game.SaveSystem.Core;

SMLogger.Log("This is a log message.");
```

Logging a Warning
```csharp
using Game.SaveSystem.Core;

SMLogger.LogWarning("This is a warning message.");
```

Logging an Error
```csharp
using Game.SaveSystem.Core;

SMLogger.LogError("This is an error message.");
```
You can find more details and examples in the [API Reference](https://github.com/Fluidios/SaveSystemWrapper/wiki/SMLogger).