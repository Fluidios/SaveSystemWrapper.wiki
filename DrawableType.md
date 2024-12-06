# DrawableType\<T\>

The DrawableType class is a serializable class that represents a type and its parent type in the Save System Wrapper.

## Properties

#### TypeName
```csharp
public string TypeName;
```
Description: Gets or sets the full name of the type.\
Type: string

#### TypeAssembly
```csharp
public string TypeAssembly;
```
Description: Gets or sets the assembly name of the type.\
Type: string

#### ParentTypeName
```csharp
public string ParentTypeName;
```
Description: Gets or sets the full name of the parent type.\
Type: string

#### ParentTypeAssembly
```csharp
public string ParentTypeAssembly;
```
Description: Gets or sets the assembly name of the parent type.\
Type: string

## Constructors

#### DrawableType(Type type)
```csharp
public DrawableType(Type type)
```
Description: Initializes a new instance of the DrawableType class with the specified type.\
Parameters:\
&emsp;Type type: The type to represent.

## Example Usage

Creating a DrawableType Instance
```csharp
using Game.SaveSystem.Core;

var drawableType = new DrawableType<SaveModuleBase>(typeof(PlayerPrefsSaveModule));
```
You can find more details and examples in the [API Reference](https://github.com/Fluidios/SaveSystemWrapper/wiki/DrawableType).