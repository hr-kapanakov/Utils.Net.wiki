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

