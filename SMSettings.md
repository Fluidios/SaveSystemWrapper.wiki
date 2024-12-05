# SMSettings

The SMSettings class provides settings for managing save operations in the Save System Wrapper.

## Properties

#### FilePath
public string FilePath { get; private set; }\
Description: Gets the file path for the save file.\
Type: string

#### SaveLocation
public Location SaveLocation { get; set; }\
Description: Gets or sets the location where the save file is stored.\
Type: SMSettings.Location\
Default: PersistentData

#### SaveSlot
public int SaveSlot { get; set; }\
Description: Gets or sets the save slot number for the save file.\
Type: int\
Default: 0

## Constructors
SMSettings()\
Description: Initializes a new instance of the SMSettings class with default settings.

SMSettings(string filePath)\
Description: Initializes a new instance of the SMSettings class with a specified file path.\
Parameters:\
&emsp;string filePath: The file path for the save file.

## Enums

Location
```csharp
public enum Location
{
    PersistentData,
    Cache
}
```
Description: Specifies the location where the save file is stored.\
Values:\
PersistentData: The save file is stored in persistent data.\
Cache: The save file is stored in cache.

## Example Usage

Creating an SMSettings Instance
```csharp
using Game.SaveSystem.Core;

var settings = new SMSettings("customSaveFile.json");
settings.SaveLocation = SMSettings.Location.Cache;
settings.SaveSlot = 1;
```
You can find more details and examples in the [API Reference](https://github.com/Fluidios/SaveSystemWrapper/wiki/SMSettings).