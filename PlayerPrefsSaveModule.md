# PlayerPrefsSaveModule

The PlayerPrefsSaveModule class is a concrete implementation of the SaveModuleBase class that uses Unity's PlayerPrefs for saving data.

## Constructors

PlayerPrefsSaveModule()\
Description: Initializes a new instance of the PlayerPrefsSaveModule class.

## Methods

#### Save\<T\>
```csharp
public override void Save<T>(string key, T value, SMSettings settings)
```
Description: Saves a value with the specified key and settings using PlayerPrefs.\
Type Parameters:\
&emsp;T: The type of the value to save.\
Parameters:\
&emsp;string key: The unique key to identify the saved data.\
&emsp;T value: The value to save.\
&emsp;SMSettings settings: The settings to use for the save operation.

#### Load\<T\>
```csharp
public override T Load<T>(string key, T defaultValue, SMSettings settings)
```
Description: Loads a value with the specified key and settings using PlayerPrefs.\
Type Parameters:\
&emsp;T: The type of the value to load.\
Parameters:\
&emsp;string key: The unique key to identify the saved data.\
&emsp;T defaultValue: The default value to return if the key does not exist.\
&emsp;SMSettings settings: The settings to use for the load operation.\
Returns:\
&emsp;T: The loaded value.

#### Delete
```csharp
public override void Delete(string key, SMSettings settings)
```
Description: Deletes the saved data with the specified key and settings using PlayerPrefs.\
Parameters:\
&emsp;string key: The unique key to identify the saved data.\
&emsp;SMSettings settings: The settings to use for the delete operation.

#### DeleteAll
```csharp
public override void DeleteAll(SMSettings settings)
```
Description: Deletes all saved data with the specified settings using PlayerPrefs.\
Parameters:\
&emsp;SMSettings settings: The settings to use for the delete operation.

#### CreateCacheFile
```csharp
protected override void CreateCacheFile(SMSettings settings)
```
Description: Not supported by PlayerPrefsSaveModule.\
Parameters:\
&emsp;SMSettings settings: The settings to use for creating the cache file.

#### SaveCacheToDisk
```csharp
public override void SaveCacheToDisk(SMSettings settings)
```
Description: Not supported by PlayerPrefsSaveModule.\
Parameters:\
&emsp;SMSettings settings: The settings to use for saving the cache file to disk.

#### CreateBackup
```csharp
public override void CreateBackup(SMSettings settings)
```
Description: Not supported by PlayerPrefsSaveModule.\
Parameters:\
&emsp;SMSettings settings: The settings to use for creating the backup.

#### RestoreBackup
```csharp
public override void RestoreBackup(SMSettings settings)
```
Description: Not supported by PlayerPrefsSaveModule.\
Parameters:\
&emsp;SMSettings settings: The settings to use for restoring the backup.

## Example Usage

Creating a PlayerPrefsSaveModule Instance
```csharp
using Game.SaveSystem.Core;

var saveModule = new PlayerPrefsSaveModule();
```

Saving Data
```csharp
using Game.SaveSystem.Core;

var settings = new SMSettings();
var saveModule = new PlayerPrefsSaveModule();
saveModule.Save("playerScore", 100, settings);
```

Loading Data
```csharp
using Game.SaveSystem.Core;

var settings = new SMSettings();
var saveModule = new PlayerPrefsSaveModule();
int playerScore = saveModule.Load("playerScore", 0, settings);
```
You can find more details and examples in the [API Reference](https://github.com/Fluidios/SaveSystemWrapper/wiki/PlayerPrefsSaveModule).