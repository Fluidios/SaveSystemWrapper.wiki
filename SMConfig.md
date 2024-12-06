# SMConfig

The SMConfig class is a ScriptableObject that provides configuration settings for the Save System Wrapper.

## Properties

#### DefaultSaveFile
```csharp
public string DefaultSaveFile { get; }
```
Description: Gets the default save file name.\
Type: string\
Default: "save.json"

#### ActiveSaveModuleType
```csharp
public Type ActiveSaveModuleType { get; }
```
Description: Gets the type of the active save module.\
Type: Type

## Fields

#### _defaultSaveFile
```csharp
[SerializeField] private string _defaultSaveFile = "save.json";
```
Description: The default save file name.\
Type: string

#### _useBackupFilesProtection
```csharp
[SerializeField] private bool _useBackupFilesProtection = false;
```
Description: Indicates whether backup files protection is enabled.\
Type: bool

#### _activeSaveModule
```csharp
[SerializeField] private DrawableType<SaveModuleBase> _activeSaveModule = new DrawableType<SaveModuleBase>(typeof(PlayerPrefsSaveModule));
```
Description: The active save module type.\
Type: DrawableType<SaveModuleBase>

## Methods

#### GetNewSaveModuleInstance
```csharp
public static SaveModuleBase GetNewSaveModuleInstance()
```
Description: Creates a new instance of the active save module.\
Returns:\
&emsp;SaveModuleBase: A new instance of the active save module.

#### GetDefaultSaveFile
```csharp
public static string GetDefaultSaveFile()
```
Description: Gets the default save file name from the configuration.\
Returns:\
&emsp;string: The default save file name.

## Example Usage

Creating a New Save Module Instance
```csharp
using Game.SaveSystem.Core;

var saveModule = SMConfig.GetNewSaveModuleInstance();
```

Getting the Default Save File Name
```csharp
using Game.SaveSystem.Core;

var defaultSaveFile = SMConfig.GetDefaultSaveFile();
```
You can find more details and examples in the [API Reference](https://github.com/Fluidios/SaveSystemWrapper/wiki/SMConfig).