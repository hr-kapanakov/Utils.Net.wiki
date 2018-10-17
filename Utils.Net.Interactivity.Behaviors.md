## `AutoCompleteBehavior`

Attached Auto Complete behavior to the `System.Windows.Controls.TextBox`.
```csharp
public class Utils.Net.Interactivity.Behaviors.AutoCompleteBehavior
    : Behavior<TextBox>, ISealable, IAnimatable, IResource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<String>` | ItemsSource | Gets or sets the collection to search for matches from. | 
| `StringComparison` | StringComparison | Gets or sets Whether or not to ignore case when searching for matches. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnAttached() | Called after the behavior is attached to an AssociatedObject. | 
| `void` | OnDetaching() | Called when the behavior is being detached from its AssociatedObject, but before it has actually occurred. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | ItemsSourceProperty | Identifies the `Utils.Net.Interactivity.Behaviors.AutoCompleteBehavior.ItemsSource` dependency property. | 
| `DependencyProperty` | StringComparisonProperty | Identifies the `Utils.Net.Interactivity.Behaviors.AutoCompleteBehavior.StringComparison` dependency property. | 


## `Behavior`

Encapsulates state information and zero or more ICommands into an attachable object.
```csharp
public abstract class Utils.Net.Interactivity.Behaviors.Behavior
    : AttachedObject, ISealable, IAnimatable, IResource

```

## `Behavior<T>`

Encapsulates state information and zero or more ICommands into an attachable object.
```csharp
public abstract class Utils.Net.Interactivity.Behaviors.Behavior<T>
    : Behavior, ISealable, IAnimatable, IResource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | AssociatedObject | Gets the object to which this `Utils.Net.Interactivity.Behaviors.Behavior`1` is attached. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Attach(`T` dependencyObject) | Attaches to the specified object. | 


## `GridViewResizeBehavior`

Attached `System.Windows.Controls.GridViewColumn` resize behavior.
```csharp
public class Utils.Net.Interactivity.Behaviors.GridViewResizeBehavior
    : Behavior<ListView>, ISealable, IAnimatable, IResource

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnAttached() | Called after the behavior is attached to an AssociatedObject. | 
| `void` | OnDetaching() | Called when the behavior is being detached from its AssociatedObject, but before it has actually occurred. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | MaxWidthProperty | Identifies the attached MaxWidth dependency property. | 
| `DependencyProperty` | MinWidthProperty | Identifies the attached MinWidth dependency property. | 
| `DependencyProperty` | WidthProperty | Identifies the attached Width dependency property. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | GetMaxWidth(`DependencyObject` obj) | Get value of the `Utils.Net.Interactivity.Behaviors.GridViewResizeBehavior.MaxWidthProperty` dependency property. | 
| `Double` | GetMinWidth(`DependencyObject` obj) | Get value of the `Utils.Net.Interactivity.Behaviors.GridViewResizeBehavior.MinWidthProperty` dependency property. | 
| `Double` | GetMultiplier(`DependencyObject` obj) | Get the multiplier of the `Utils.Net.Interactivity.Behaviors.GridViewResizeBehavior.WidthProperty`. | 
| `Double` | GetPercentage(`DependencyObject` obj) | Get the percentage of the `Utils.Net.Interactivity.Behaviors.GridViewResizeBehavior.WidthProperty`. | 
| `Double` | GetStaticWidth(`DependencyObject` obj) | Get the static width of the `Utils.Net.Interactivity.Behaviors.GridViewResizeBehavior.WidthProperty`. | 
| `String` | GetWidth(`DependencyObject` obj) | Get value of the `Utils.Net.Interactivity.Behaviors.GridViewResizeBehavior.WidthProperty` dependency property. | 
| `Boolean` | IsStaticWidth(`DependencyObject` obj) | Determine if `Utils.Net.Interactivity.Behaviors.GridViewResizeBehavior.WidthProperty` is a static. | 
| `void` | SetMaxWidth(`DependencyObject` obj, `Double` value) | Set value to the `Utils.Net.Interactivity.Behaviors.GridViewResizeBehavior.MaxWidthProperty` dependency property. | 
| `void` | SetMinWidth(`DependencyObject` obj, `Double` value) | Set value to the `Utils.Net.Interactivity.Behaviors.GridViewResizeBehavior.MinWidthProperty` dependency property. | 
| `void` | SetWidth(`DependencyObject` obj, `String` value) | Set value to the `Utils.Net.Interactivity.Behaviors.GridViewResizeBehavior.WidthProperty` dependency property. | 


## `GridViewSortBehavior`

Attached behavior to `System.Windows.Controls.ListView` to sort columns of the `System.Windows.Controls.GridView`.
```csharp
public class Utils.Net.Interactivity.Behaviors.GridViewSortBehavior
    : Behavior<ListView>, ISealable, IAnimatable, IResource

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnAttached() | Called after the behavior is attached to an AssociatedObject. | 
| `void` | OnDetaching() | Called when the behavior is being detached from its AssociatedObject, but before it has actually occurred. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | SortByProperty | Identifies the attached SortBy dependency property. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | GetSortBy(`DependencyObject` obj) | Get value of the `Utils.Net.Interactivity.Behaviors.GridViewSortBehavior.SortByProperty` dependency property. | 
| `void` | SetSortBy(`DependencyObject` obj, `String` value) | Set value to the `Utils.Net.Interactivity.Behaviors.GridViewSortBehavior.SortByProperty` dependency property. | 


## `ListViewExtensionBehavior`

Attached functionality extension behavior for `System.Windows.Controls.ListView`.
```csharp
public class Utils.Net.Interactivity.Behaviors.ListViewExtensionBehavior
    : Behavior<ListView>, ISealable, IAnimatable, IResource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsDeselectEnable | Gets or sets a value indicating whether to deselect by clicking over blank space is enabled. | 
| `INotifyCollectionChanged` | SelectedItems | Gets or sets the selected item of the `System.Windows.Controls.TreeView`. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnAttached() | Called after the behavior is attached to an AssociatedObject. | 
| `void` | OnDetaching() | Called when the behavior is being detached from its AssociatedObject, but before it has actually occurred. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | IsDeselectEnableProperty | Identifies the `Utils.Net.Interactivity.Behaviors.ListViewExtensionBehavior.IsDeselectEnable` dependency property. | 
| `DependencyProperty` | SelectedItemsProperty | Identifies the `Utils.Net.Interactivity.Behaviors.ListViewExtensionBehavior.SelectedItems` dependency property. | 


## `TreeViewExtensionBehavior`

Attached functionality extension behavior for `System.Windows.Controls.TreeView`.
```csharp
public class Utils.Net.Interactivity.Behaviors.TreeViewExtensionBehavior
    : Behavior<TreeView>, ISealable, IAnimatable, IResource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsDeselectEnable | Gets or sets a value indicating whether to deselect by clicking over blank space is enabled. | 
| `Object` | SelectedItem | Gets or sets the selected item of the `System.Windows.Controls.TreeView`. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnAttached() | Called after the behavior is attached to an AssociatedObject. | 
| `void` | OnDetaching() | Called when the behavior is being detached from its AssociatedObject, but before it has actually occurred. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `DependencyProperty` | IsDeselectEnableProperty | Identifies the `Utils.Net.Interactivity.Behaviors.TreeViewExtensionBehavior.IsDeselectEnable` dependency property. | 
| `DependencyProperty` | SelectedItemProperty | Identifies the `Utils.Net.Interactivity.Behaviors.TreeViewExtensionBehavior.SelectedItem` dependency property. | 


