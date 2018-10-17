## `EventTrigger`

A trigger that listens for a specified event on its source and fires when that event is fired.
```csharp
public class Utils.Net.Interactivity.Triggers.EventTrigger
    : Trigger, ISealable, IAnimatable, IResource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | EventName | Gets or sets the name of the event to listen for. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnAttached() | Called after the behavior is attached to an AssociatedObject. | 
| `void` | OnDetaching() | Called when the behavior is being detached from its AssociatedObject,  but before it has actually occurred. | 
| `void` | OnEvent(`Object` eventArgs) | Called when the event associated with this `Utils.Net.Interactivity.Triggers.EventTrigger` is fired.  By default, this will invoke all actions on the trigger. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | EventNameProperty | Identifies the `Utils.Net.Interactivity.Triggers.EventTrigger.EventName` dependency property. | 


## `Trigger`

Represents an object that can invoke Actions conditionally.
```csharp
public abstract class Utils.Net.Interactivity.Triggers.Trigger
    : AttachedObject, ISealable, IAnimatable, IResource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `FreezableCollection<TriggerAction>` | Actions | Gets the actions associated with this trigger. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | InvokeActions(`Object` parameter) | Invoke all actions associated with this trigger. | 
| `void` | OnAttached() | Called after the behavior is attached to an AssociatedObject. | 
| `void` | OnDetaching() | Called when the behavior is being detached from its AssociatedObject,  but before it has actually occurred. | 


## `Trigger<T>`

Represents an object that can invoke actions conditionally.
```csharp
public abstract class Utils.Net.Interactivity.Triggers.Trigger<T>
    : Trigger, ISealable, IAnimatable, IResource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | AssociatedObject | Gets the object to which this `Utils.Net.Interactivity.Triggers.Trigger`1` is attached. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Attach(`T` dependencyObject) | Attaches to the specified object. | 


