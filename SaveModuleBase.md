# SaveModuleBase

The SaveModuleBase class is an abstract base class that defines the interface for save modules in the Save System Wrapper.

## Methods

#### Save\<T\>
```csharp
public abstract void Save<T>(string key, T value, SMSettings settings);
```
Description: Saves a value with the specified key and settings.\
Type Parameters:\
&emsp;T: The type of the value to save.\
Parameters:\
&emsp;string key: The unique key to identify the saved data.\
&emsp;T value: The value to save.\
&emsp;SMSettings settings: The settings to use for the save operation.

#### Load\<T\>
```csharp
public abstract T Load<T>(string key, T defaultValue, SMSettings settings);
```
Description: Loads a value with the specified key and settings.\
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
public abstract void Delete(string key, SMSettings settings);
```
Description: Deletes the saved data with the specified key and settings.\
Parameters:\
&emsp;string key: The unique key to identify the saved data.\
&emsp;SMSettings settings: The settings to use for the delete operation.

#### DeleteAll
```csharp
public abstract void DeleteAll(SMSettings settings);
```
Description: Deletes all saved data with the specified settings.\
Parameters:\
&emsp;SMSettings settings: The settings to use for the delete operation.

#### CreateCacheFile
```csharp
protected abstract void CreateCacheFile(SMSettings settings);
```
Description: Creates a cache file with the specified settings.\
Parameters:\
&emsp;SMSettings settings: The settings to use for creating the cache file.

#### SaveCacheToDisk
```csharp
public abstract void SaveCacheToDisk(SMSettings settings);
```
Description: Saves the cache file to disk with the specified settings.\
Parameters:\
&emsp;SMSettings settings: The settings to use for saving the cache file to disk.

#### CreateBackup
```csharp
public abstract void CreateBackup(SMSettings settings);
```
Description: Creates a backup of the saved data with the specified settings.\
Parameters:\
&emsp;SMSettings settings: The settings to use for creating the backup.

#### RestoreBackup
```csharp
public abstract void RestoreBackup(SMSettings settings);
```
Description: Restores the backup of the saved data with the specified settings.\
Parameters:\
&emsp;SMSettings settings: The settings to use for restoring the backup.

## Example Usage

Implementing a Custom Save Module
```csharp
using Game.SaveSystem.Core;

public class CustomSaveModule : SaveModuleBase
{
    public override void Save<T>(string key, T value, SMSettings settings)
    {
        // Custom save logic
    }

    public override T Load<T>(string key, T defaultValue, SMSettings settings)
    {
        // Custom load logic
        return defaultValue;
    }

    public override void Delete(string key, SMSettings settings)
    {
        // Custom delete logic
    }

    public override void DeleteAll(SMSettings settings)
    {
        // Custom delete all logic
    }

    protected override void CreateCacheFile(SMSettings settings)
    {
        // Custom create cache file logic
    }

    public override void SaveCacheToDisk(SMSettings settings)
    {
        // Custom save cache to disk logic
    }

    public override void CreateBackup(SMSettings settings)
    {
        // Custom create backup logic
    }

    public override void RestoreBackup(SMSettings settings)
    {
        // Custom restore backup logic
    }
}
```
You can find more details and examples in the [API Reference](https://github.com/Fluidios/SaveSystemWrapper/wiki/SaveModuleBase).