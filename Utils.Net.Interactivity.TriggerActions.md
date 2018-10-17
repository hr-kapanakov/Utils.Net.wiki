## `InvokeCommandAction`

Executes a specified ICommand when invoked.
```csharp
public class Utils.Net.Interactivity.TriggerActions.InvokeCommandAction
    : TriggerAction, ISealable, IAnimatable, IResource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICommand` | Command | Gets or sets the command this action should invoke. | 
| `String` | CommandName | Gets or sets the name of the command this action should invoke. | 
| `Object` | CommandParameter | Gets or sets the command parameter.  This is the value passed to ICommand.CanExecute and ICommand.Execute. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Invoke(`Object` parameter) | Invokes the action. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | CommandParameterProperty | Identifies the `Utils.Net.Interactivity.TriggerActions.InvokeCommandAction.CommandParameter` dependency property. | 
| `DependencyProperty` | CommandProperty | Identifies the `Utils.Net.Interactivity.TriggerActions.InvokeCommandAction.Command` dependency property. | 


## `TriggerAction`

Represents an attachable object that encapsulates a unit of functionality.
```csharp
public abstract class Utils.Net.Interactivity.TriggerActions.TriggerAction
    : AttachedObject, ISealable, IAnimatable, IResource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsEnabled | Gets or sets a value indicating whether this action will run when invoked. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | CallInvoke(`Object` parameter) |  | 
| `void` | Invoke(`Object` parameter) | Invokes the action. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | IsEnabledProperty | Identifies the `Utils.Net.Interactivity.TriggerActions.TriggerAction.IsEnabled` dependency property. | 


## `TriggerAction<T>`

Represents an attachable object that encapsulates a unit of functionality.
```csharp
public abstract class Utils.Net.Interactivity.TriggerActions.TriggerAction<T>
    : TriggerAction, ISealable, IAnimatable, IResource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | AssociatedObject | Gets the object to which this `Utils.Net.Interactivity.TriggerActions.TriggerAction`1` is attached. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Attach(`T` dependencyObject) | Attaches to the specified object. | 


