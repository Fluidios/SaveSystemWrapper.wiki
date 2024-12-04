## Usage
Here is a basic example of how to use SSW in your project:

### Saving Data
```csharp
using Game.SaveSystem.Core;

var saveData = new SaveData();
saveData.PlayerName = "Player1";
saveData.Score = 1000;

SaveManager.Save("saveDataKey", saveData);
```

### Loading Data
```csharp
using Game.SaveSystem.Core;

var saveData = SaveSystem.Load<SaveData>("saveDataKey", defaultValue: new SaveData());
Console.WriteLine($"Player Name: {saveData.PlayerName}, Score: {saveData.Score}");
```