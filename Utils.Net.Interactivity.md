## `AttachedObject`

Object that can be attached to another dependency object.
```csharp
public abstract class Utils.Net.Interactivity.AttachedObject
    : Animatable, ISealable, IAnimatable, IResource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyObject` | AssociatedObject | Gets the associated object. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Attach(`DependencyObject` dependencyObject) | Attaches to the specified object. | 
| `Freezable` | CreateInstanceCore() | Creates a new instance of the `System.Windows.Freezable` derived class. | 
| `void` | Detach() | Detaches this instance from its associated object. | 
| `void` | OnAttached() | Called after the behavior is attached to an AssociatedObject. | 
| `void` | OnDetaching() | Called when the behavior is being detached from its AssociatedObject,  but before it has actually occurred. | 


## `Interaction`

Static class that owns the Triggers and Behaviors attached properties.  Handles propagation of AssociatedObject change notifications.
```csharp
public static class Utils.Net.Interactivity.Interaction

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `FreezableCollection<Behavior>` | GetBehaviors(`DependencyObject` obj) | Gets the Behaviors associated with a specified object. | 
| `FreezableCollection<Trigger>` | GetTriggers(`DependencyObject` obj) | Gets the Triggers associated with a specified object. | 


