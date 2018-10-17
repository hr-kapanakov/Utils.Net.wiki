## `NumericAttribute`

Specifies that property is of numeric type.
```csharp
public class Utils.Net.Attributes.NumericAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Maximum | Gets the maximum value allowed. | 
| `Double` | Minimum | Gets the minimum value allowed. | 
| `Double` | Step | Gets the increment/decrement step of the value. | 
| `String` | StringFormat | Gets the string format used to convert value to `System.String`. | 


## `SettingAttribute`

Specifies that property is a setting.
```csharp
public class Utils.Net.Attributes.SettingAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Category | Gets the setting's category. | 
| `String` | Command | Gets the setting's command. | 
| `String` | DisplayName | Gets the setting's display name. | 
| `String` | Group | Gets the setting's group. | 
| `String` | SortName | Gets the settings's sort name. | 


