# SaveManager
The SaveManager class provides static methods for saving and loading data using a specified save module. It includes methods for saving, loading, deleting keys, deleting all data, creating backups, and restoring backups.

## Methods
#### Save
public static void Save<T>(string key, T value, SMSettings settings = null)\
Description: Saves the specified value under the given key.\
Parameters:\
&emsp;string key: The key to save the value under.\
&emsp;T value: The value to be saved.\
&emsp;SMSettings settings (optional): Settings for the save operation.\
#### Load
public static T Load<T>(string key, T defaultValue, SMSettings settings = null)\
Description: Loads the value stored under the given key.\
Parameters:\
&emsp;string key: The key to load the value from.\
&emsp;T defaultValue: The default value to return if the key does not exist.\
&emsp;SMSettings settings (optional): Settings for the load operation.\
Returns: The value stored under the key or the default value if the key does not exist.
#### DeleteKey
public static void DeleteKey(string key, SMSettings settings = null)\
Description: Deletes the value stored under the specified key.\
Parameters:\
&emsp;string key: The key to delete.\
&emsp;SMSettings settings (optional): Settings for the delete operation.\
#### DeleteAll
public static void DeleteAll(SMSettings settings = null)\
Description: Deletes all stored values.\
Parameters:\
&emsp;SMSettings settings (optional): Settings for the delete operation.\
#### CreateBackup
public static void CreateBackup(SMSettings settings)\
Description: Creates a backup of the current state.\
Parameters:\
&emsp;SMSettings settings: Settings for the backup operation.
#### RestoreBackup
public static void RestoreBackup(SMSettings settings)\
Description: Restores the state from the last backup.\
Parameters:\
&emsp;SMSettings settings: Settings for the restore operation.
## Example Usage
#### Saving Data
```csharp
using Game.SaveSystem.Core;

var saveData = new SaveData();
saveData.PlayerName = "Player1";
saveData.Score = 1000;

SaveManager.Save("saveDataKey", saveData);
```
#### Loading Data
```csharp
using Game.SaveSystem.Core;

var saveData = SaveManager.Load<SaveData>("saveDataKey", defaultValue: new SaveData());
Console.WriteLine($"Player Name: {saveData.PlayerName}, Score: {saveData.Score}");

```
You can find more details and examples in the [API Reference](https://github.com/Fluidios/SaveSystemWrapper/wiki/API-Reference).