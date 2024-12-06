# DrawableTypeDrawer

The DrawableTypeDrawer class is a custom property drawer for the DrawableType class in the Save System Wrapper.

## Methods

#### OnGUI
```csharp
public override void OnGUI(Rect position, SerializedProperty property, GUIContent label)
```
Description: Renders the GUI for the DrawableType property.\
Parameters:\
&emsp;Rect position: The position to draw the property.\
&emsp;SerializedProperty property: The serialized property to draw.\
&emsp;GUIContent label: The label for the property.

## Example Usage

Using DrawableTypeDrawer in a ScriptableObject
```csharp
using Game.SaveSystem.Core;
using UnityEngine;

public class ExampleScriptableObject : ScriptableObject
{
    [SerializeField] private DrawableType<SaveModuleBase> saveModuleType;
}
```
You can find more details and examples in the [API Reference](https://github.com/Fluidios/SaveSystemWrapper/wiki/DrawableTypeDrawer).