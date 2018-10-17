## `CombiningConverter`

Represents the converter that executes consecutive two converters.
```csharp
public class Utils.Net.Converters.CombiningConverter
    : IValueConverter

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IValueConverter` | Converter1 | Gets or sets the first converter to be executed. | 
| `IValueConverter` | Converter2 | Gets or sets the second converter to be executed. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Convert(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) | Converts a value by passing it consecutive to the set converters. | 
| `Object` | ConvertBack(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) | Converts back a value by passing it consecutive to the set converters in back order. | 


## `InverseBooleanConverter`

Represents the converter that inverse boolean value.
```csharp
public class Utils.Net.Converters.InverseBooleanConverter
    : IValueConverter

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Convert(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) | Converts a `System.Boolean` value to its inverse. | 
| `Object` | ConvertBack(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) | Converts a `System.Boolean` value to its inverse. | 


## `MultiBooleanConverter`

Represents the converter that converts multi boolean to single one.
```csharp
public class Utils.Net.Converters.MultiBooleanConverter
    : IMultiValueConverter

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Convert(`Object[]` values, `Type` targetType, `Object` parameter, `CultureInfo` culture) | Converts multi `System.Boolean` values to a single boolean. | 
| `Object[]` | ConvertBack(`Object` value, `Type[]` targetTypes, `Object` parameter, `CultureInfo` culture) | Converter cannot be used in back direction. | 


## `StringNullOrEmptyConverter`

Represents the converter that converts a `System.String` to `System.Boolean` by calling string.IsNullOrEmpty function.
```csharp
public class Utils.Net.Converters.StringNullOrEmptyConverter
    : IValueConverter

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Convert(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) | Converts a `System.String` to `System.Boolean` by calling string.IsNullOrEmpty function. | 
| `Object` | ConvertBack(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) | Converter cannot be used in back direction. | 


## `StringToUriConverter`

Represents the converter that converts String values to Uri values.
```csharp
public class Utils.Net.Converters.StringToUriConverter
    : IValueConverter

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Convert(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) | Converts a `System.String` value to a `System.Uri` value. | 
| `Object` | ConvertBack(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) | Converts a `System.Uri` value to a `System.String` value. | 


## `TypeOfConverter`

Represents the converter that converts a value to it's type.
```csharp
public class Utils.Net.Converters.TypeOfConverter
    : IValueConverter

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Convert(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) | Converts a value to it's type. | 
| `Object` | ConvertBack(`Object` value, `Type` targetType, `Object` parameter, `CultureInfo` culture) | Converter cannot be used in back direction. | 


