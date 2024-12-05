## Usage
Here is a basic example of how to use SSW in your project:

### Saving Data
```csharp
using Game.SaveSystem.Core;

var saveData = new SaveData();
saveData.PlayerName = "Player1";
saveData.Score = 1000;
//save data at saveDataKey at default save file save slot 0
SaveManager.Save("saveDataKey", saveData);
//save data at saveDataKey at saveAchievements.json file at slot 1
SaveManager.Save("saveDataKey", saveData, new SMSettings("saveAchievements.json"){SaveSlot = 1}));
```

### Loading Data
```csharp
using Game.SaveSystem.Core;

var saveData = SaveSystem.Load<SaveData>("saveDataKey", defaultValue: new SaveData());
Console.WriteLine($"Player Name: {saveData.PlayerName}, Score: {saveData.Score}");
```

### Deleting Data
```csharp
using Game.SaveSystem.Core;

//you can delete specific key in default save file in slot 0
SaveManager.DeleteKey("saveDataKey");
//you can delete specific key in default save file in slot 1
SaveManager.DeleteKey("saveDataKey", new SMSettings(){SaveSlot = 1});
//delete specific key in file "achievements.json" save slot 0
SaveManager.DeleteKey("saveDataKey", new SMSettings("achievementsSave.json");
//delete save file "achievementsSave.json" in save slot 1
SaveManager.DeleteAll(new SMSettings("achievementsSave.json"){SaveSlot = 1});
//you can delete all save files in 0 save slot
SaveManager.DeleteAll();
//delete all save files in 1 save slot
SaveManager.DeleteAll(new SMSettings(string.Empty){SaveSlot = 1});
```