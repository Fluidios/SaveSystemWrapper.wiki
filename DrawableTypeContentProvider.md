# DrawableTypeContentProvider

The DrawableTypeContentProvider class provides content for the search window used in the DrawableTypeDrawer.

## Properties

#### DefaultMessage
public string DefaultMessage { get; set; }\
Description: Gets or sets the default message to display when no type is selected.\
Type: string

#### _paths
public List<string> _paths { get; set; }\
Description: Gets or sets the list of type paths.\
Type: List<string>

#### CloseWhenAudioSelected
public bool CloseWhenAudioSelected { get; set; }\
Description: Gets or sets a value indicating whether the search window should close when a type is selected.\
Type: bool

#### _onAudioKeySelectedCallback
public Action<string> _onAudioKeySelectedCallback { get; set; }\
Description: Gets or sets the callback to invoke when a type is selected.\
Type: Action<string>

## Methods

#### OnEnable
```csharp
private void OnEnable()
```
Description: Called when the DrawableTypeContentProvider is enabled.

#### CreateSearchTree
```csharp
public List<SearchTreeEntry> CreateSearchTree(SearchWindowContext context)
```
Description: Creates the search tree for the search window.\
Parameters:\
&emsp;SearchWindowContext context: The context for the search window.\
Returns:\
&emsp;List<SearchTreeEntry>: The search tree entries.

#### OnSelectEntry
```csharp
public bool OnSelectEntry(SearchTreeEntry entry, SearchWindowContext context)
```
Description: Called when a search tree entry is selected.\
Parameters:\
&emsp;SearchTreeEntry entry: The selected search tree entry.\
&emsp;SearchWindowContext context: The context for the search window.\
Returns:\
&emsp;bool: True if the entry was successfully selected; otherwise, false.

## Example Usage

Creating a DrawableTypeContentProvider Instance
```csharp
using Game.SaveSystem.Editor;

var provider = ScriptableObject.CreateInstance<DrawableTypeContentProvider>();
provider.DefaultMessage = "Select a type";
provider._paths = new List<string> { "Type1", "Type2" };
provider.CloseWhenAudioSelected = true;
provider._onAudioKeySelectedCallback = (type) => Debug.Log($"Selected type: {type}");
```
You can find more details and examples in the [API Reference](https://github.com/Fluidios/SaveSystemWrapper/wiki/DrawableTypeContentProvider).