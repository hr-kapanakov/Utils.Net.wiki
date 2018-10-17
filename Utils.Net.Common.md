## `BindingProxy`

Represent a `System.Windows.Freezable` object which allow to bind to `Utils.Net.Common.BindingProxy.Data` property.
```csharp
public class Utils.Net.Common.BindingProxy
    : Freezable, ISealable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | Data | Gets or sets the bindable data. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | As() | Cast `Utils.Net.Common.BindingProxy.Data` to the set type. | 
| `Freezable` | CreateInstanceCore() | Creates a new instance of the `System.Windows.Freezable` derived class. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | DataProperty | Identifies the `Utils.Net.Common.BindingProxy.Data` dependency property. | 


## `EventArgs<T>`

Represents a class that provides a value to use for events.
```csharp
public class Utils.Net.Common.EventArgs<T>
    : EventArgs

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Value | Gets the value of the event data. | 


## `RelayCommand`

Class representing RelayCommand. Implements ICommand interface.
```csharp
public class Utils.Net.Common.RelayCommand
    : ICommand

```

Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler` | CanExecuteChanged | Can execute handler for can execute changed. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanExecute(`Object` parameter) | Checks if a command can be executed. | 
| `void` | Execute(`Object` parameter) | Executes the command action. | 


## `RelayCommand<T>`

Class representing generic RelayCommand. Implements ICommand interface.
```csharp
public class Utils.Net.Common.RelayCommand<T>
    : RelayCommand, ICommand

```

## `ValidationRule`

Provides a way to create a delegate rule in order to check the validity of user input.
```csharp
public class Utils.Net.Common.ValidationRule
    : ValidationRule

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `BindingProxy` | Validator | Gets or sets `Utils.Net.Common.BindingProxy` to the `Utils.Net.Common.ValidationRule.ValidationDelegate`. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ValidationResult` | Validate(`Object` value, `CultureInfo` cultureInfo) | Performs validation checks on a value. | 


